## Evaluate RubyShell on term
The following Zsh plugin allows the following:

```zsh
rb ls.lines.count | cat
rb ls.lines.count > count.txt
```

It also stores the original ruby command in the .zsh_history file.

```shell
function _rb_parser() {
  if [[ "$BUFFER" == rb\ * ]]; then
    local original="$BUFFER"
    local rest="${BUFFER#rb }"
    local -a ops=(' || ' ' && ' ' >> ' ' << ' ' | ' ' > ' ' < ' ' & ')
    local best_pos=$(( ${#rest} + 1 ))
    local best_op=""
    
    for op in "${ops[@]}"; do
      local tmp="${rest%%${op}*}"
      local pos=$(( ${#tmp} + 1 ))
      if (( pos <= ${#rest} && pos < best_pos )); then
        best_pos=$pos
        best_op="$op"
      fi
    done
    
    print -s "$original"  # Add original to history
    
    if [[ -n "$best_op" ]]; then
      local code="${rest[1,$((best_pos - 1))]}"
      local suffix="${rest[$best_pos,-1]}"
      local full="extend RubyShell::Executor; puts(${code})"
      BUFFER=" ruby -r rubyshell -e ${(qq)full}${suffix}"  # Space prefix = skip history
    else
      local full="extend RubyShell::Executor; puts(${rest})"
      BUFFER=" ruby -r rubyshell -e ${(qq)full}"
    fi
  fi
  zle .accept-line
}

zle -N accept-line _rb_parser
```
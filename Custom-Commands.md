## Grouping Custom Commands

Put custom commands in an `autogroup` in your `.vimrc`, like so:

```vim
augroup flog
  autocmd FileType floggraph nno <buffer> x :<C-U>call flog#run_command('command goes here')<CR>
  " etc.
augroup END
```

## User-Submitted Commands

### Create a Fixup Commit

This will create a fixup commit for the commit under the cursor in normal mode when pressing `cf`.
Fixup commits are automatically applied to other commits when running `git rebase --autosquash`.

```vim
autocmd FileType floggraph nno <buffer> cf :<C-U>call flog#run_command('Git commit -m "fixup! %h"', 0, 1)<CR>
```

### Reset to Commit

This will reset to the selected commit using `--mixed` with `cv`, and using `--hard` with `cV`.

```vim
autocmd FileType floggraph nno <buffer> cv :<C-U>call flog#run_command("Git reset --mixed %h", 0, 1)<CR>
autocmd FileType floggraph nno <buffer> cV :<C-U>call flog#run_command("Git reset --hard %h", 0, 1)<CR>
```

### Merge with --no-ff

This changes the `cm` binding to automatically merge the first local branch under the cursor with the `--no-ff` binding.

```vim
autocmd FileType floggraph nno <buffer> cm :<C-U>call flog#run_command('Git merge %l --no-ff', 0, 1)<CR>
```

### Disable Split While Jumping Refs

By default `]r`/`[r` opens a split after jumping.
This disables that behaviour.

```vim
autocmd FileType floggraph nno <buffer> <silent> ]r :<C-U>call flog#next_ref()<CR>
autocmd FileType floggraph nno <buffer> <silent> [r :<C-U>call flog#previous_ref()<CR>
```
## Grouping Custom Commands

Put custom commands in an `autogroup` in your `.vimrc`, like so:

**v1**

```vim
augroup flog
  autocmd FileType floggraph nno <buffer> x :<C-U>call flog#run_command('command goes here')<CR>
  " etc.
augroup END
```

**v2**

```vim
augroup flog
  autocmd FileType floggraph nno <buffer> x :<C-U>call flog#Exec('command goes here')<CR>
  autocmd FileType floggraph nno <buffer> x :<C-U>exec flog#Format('command goes here')<CR>
  " etc.
augroup END
```

## User-Submitted Commands

### Create a Fixup Commit

This will create a fixup commit for the commit under the cursor in normal mode when pressing `cf`.
Fixup commits are automatically applied to other commits when running `git rebase --autosquash`.

**v1**

```vim
autocmd FileType floggraph nno <buffer> cf :<C-U>call flog#run_command('Git commit -m "fixup! %h"', 0, 1)<CR>
```

**v2**

```vim
autocmd FileType floggraph nno <buffer> cf :<C-U>exec flog#Format('Floggit -u commit -m "fixup! %h"')<CR>
```

### Reset to Commit

This will reset to the selected commit using `--mixed` with `cv`, and using `--hard` with `cV`.

**v1**

```vim
autocmd FileType floggraph nno <buffer> cv :<C-U>call flog#run_command("Git reset --mixed %h", 0, 1)<CR>
autocmd FileType floggraph nno <buffer> cV :<C-U>call flog#run_command("Git reset --hard %h", 0, 1)<CR>
```

**v2**

```vim
autocmd FileType floggraph nno <buffer> cv :<C-U>exec flog#Format("Floggit -u reset --mixed %h")<CR>
autocmd FileType floggraph nno <buffer> cV :<C-U>exec flog#Format("Floggit -u reset --hard %h")<CR>
```

### Merge with --no-ff

This changes the `cm` binding to automatically merge the first local branch under the cursor with the `--no-ff` binding.

**v1**

```vim
autocmd FileType floggraph nno <buffer> cm :<C-U>call flog#run_command('Git merge %l --no-ff', 0, 1)<CR>
```

**v2**

```vim
autocmd FileType floggraph nno <buffer> cm :<C-U>exec flog#Format('Floggit -u merge %l --no-ff')<CR>
```

### Disable Split While Jumping Refs

By default `]r`/`[r` opens a split after jumping.
This disables that behaviour.

**v1**

```vim
autocmd FileType floggraph nno <buffer> <silent> ]r :<C-U>call flog#next_ref()<CR>
autocmd FileType floggraph nno <buffer> <silent> [r :<C-U>call flog#previous_ref()<CR>
```

**v2**

This is the default behavior in v2.

### Enable Diff Links For `git diff` Subcommands

Fugitive has a problem with diff links when running any `git diff` subcommand: see [this related issue](https://github.com/rbong/vim-flog/issues/82).

This is a workaround for that behavior.

**v1**

```vim
autocmd FileType floggraph nno <buffer> <silent> <Plug>(FlogVDiffSplitRight) :<C-U>call flog#run_tmp_command('vertical belowright Git show HEAD %h')<CR>
autocmd FileType floggraph vno <buffer> <silent> <Plug>(FlogVDiffSplitRight) :<C-U>call flog#run_tmp_command("vertical belowright Git show %(h'>) %(h'<)")<CR>
autocmd FileType floggraph nno <buffer> <silent> <Plug>(FlogVDiffSplitLastCommitRight) :<C-U> call flog#run_tmp_command("vertical belowright Git show %(h'!) %H")<CR>
```

**v2**

```vim
autocmd FileType floggraph nno <buffer> <silent> <Plug>(FlogVDiffSplitRight) :<C-U>exec flog#Format('vertical belowright Floggit -t show HEAD %h')<CR>
autocmd FileType floggraph vno <buffer> <silent> <Plug>(FlogVDiffSplitRight) :<C-U>exec flog#Format("vertical belowright Floggit -t show %(h'>) %(h'<)")<CR>
autocmd FileType floggraph nno <buffer> <silent> <Plug>(FlogVDiffSplitLastCommitRight) :<C-U> exec flog#Format("vertical belowright Floggit -t show %(h'!) %H")<CR>
```
# py-15-git

This repository contains a small Python module `mymod.py` with two functions, `greet` and `add`, and a script `main.py` that imports it. To run it, open the repository folder in a terminal and run `python3 main.py`.

`git status` does not show `__pycache__/` because the file `.gitignore` contains the line `__pycache__/`, so Git ignores this folder.

## My history

```
3ee6a27 Add my module and the script that uses it
ada9317 Add .gitignore
```

## AI log

- Просила AI пояснити покроково що за чим робити, які команди сюди пасують, також пояснення помилок
- Команди Git набирала сама
- Я не вставляла в чат токени, паролі чи вміст .env.

## How to run

```
python3 main.py
```

## Errors

### 1. git commit without git add

```
$ git commit -m "Test commit"
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   main.py

no changes added to commit (use "git add" and/or "git commit -a")
```

Git каже, що зміни в main.py не додані в індекс (not staged), тому треба спершу виконати git add main.py, а потім повторити коміт.

### 2. git status outside a repository

```
$ git status
fatal: not a git repository (or any of the parent directories): .git
```

Git каже, що ця папка не є git-репозиторієм (немає папки .git ні тут, ні в батьківських), тому треба перейти в папку проєкту, наприклад py-15-git, або виконати git init, якщо тут має бути новий репозиторій.

## Pull request

https://github.com/sunswan/py-15-git/pull/1


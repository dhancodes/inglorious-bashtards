This a place to put the bash scripts I adorn.

Copy them and use as your own.

Somethings are copied and mostly is inspired by the scripts I have
seen in the wild. I hope you enjoy them as me.

# Spliting files for github

Splits a file into 45 MB chunks (GitHub's size limit) and writes a sha256 checksum to verify the reassembled file.
```bash
#!/usr/bin/env bash
set -euo pipefail
[ -f "$1" ] || { echo "usage: gsplit45 file [size]"; exit 1; }
split -b "${2:-45m}" -d -a 3 --additional-suffix=.part "$1" "$1."
sha256sum "$1" > "$1.sha256"
```

# Getting your ip address

Prints the router (gateway), local and external IP addresses, trying several fallback tools and services.
```bash
#!/usr/bin/env sh

usage() {
  printf "%s\n" "desc: display external ip address"
  printf "\n"
  printf "%s\n" "usage: ${0##*/}"
}
if [ "$1" = -h ] || [ "$1" = --help ]; then
  usage
  exit 0
else
  printf "%s\n" "Router IP (Gateway): $(ip route | awk '/via/ {print $3}' || route -n |  awk 'FNR == 3 {print $2}' || netstat -rn | awk 'FNR == 3 {print $2}')"
  printf "%s\n" "Local IP (Private IP): $(ip addr | awk '/global/ {print $2}' | cut -d'/' -f1 | head -n1 || ifconfig | awk '/inet/ {print $2}' | head -n1)"
  printf "%s\n" "External IP (Public IP): $(curl -s ifconfig.co || \
    curl -s ipinfo.io/ip || \
    curl -s icanhazip.com || \
    curl -s checkip.amazonaws.com || \
    curl -s smart-ip.net/myip || \
    (curl -s pasteip.me/api/cli/ && echo) || \
    curl -s http://checkip.dyndns.org | grep -o '[[:digit:].]\+')"
fi
```

# open git in browser

Opens the repo's GitHub/GitLab/Bitbucket page in the browser, or prints the URL over SSH. Uses fzf if there are several remotes, and points at the current subfolder and branch.
```bash
#!/usr/bin/env bash

mapfile -t remotes < <(git remote -v | awk '$3 == "(fetch)" { print $1 "\t" $2 }')
(( ${#remotes[@]} )) || { echo "No git remotes found" >&2; exit 1; }

if (( ${#remotes[@]} == 1 )); then
    choice=${remotes[0]}
else
    choice=$(printf '%s\n' "${remotes[@]}" | fzf --reverse --prompt='remote> ' --height=~10) || exit 0
fi
url=${choice#*$'\t'}

case $url in
    *github.com*|*gitlab.com*|*bitbucket.org*) ;;
    *) echo "Remote is not on GitHub, GitLab, or Bitbucket: $url" >&2; exit 1 ;;
esac

# Normalize git@host:user/repo.git, ssh://git@host/..., and https://user@host/... to https://host/user/repo
url=${url#ssh://}
url=${url#http://}
url=${url#https://}
url=${url#*@}
url=${url/:/\/}
url=https://${url%.git}

# If inside a subfolder, point at that folder on the current branch
prefix=$(git rev-parse --show-prefix)
if [[ -n $prefix ]]; then
    ref=$(git symbolic-ref --quiet --short HEAD || git rev-parse HEAD)
    prefix=${prefix%/}
    case $url in
        *github.com*)    url=$url/tree/$ref/$prefix ;;
        *gitlab.com*)    url=$url/-/tree/$ref/$prefix ;;
        *bitbucket.org*) url=$url/src/$ref/$prefix ;;
    esac
fi

echo "$url"
if [[ -z ${SSH_CONNECTION:-} ]]; then
	xdg-open "$url" >/dev/null 2>&1
fi
exit 0
```

# plot tsv files easily (this is python)

Plots column 2 against column 1 of a TSV file, using the header line as axis labels, and saves `<file>.png`.
```bash
#!/usr/bin/env python3
"""Plot a tab-separated file. First line = column headers (used as axis labels).

Usage: plot.py data.tsv [title]
"""
import sys

import matplotlib
matplotlib.use("Agg")  # no display needed
import matplotlib.pyplot as plt
import numpy as np

if len(sys.argv) < 2:
    sys.exit("Usage: plot.py data.tsv [title]")

path = sys.argv[1]
title = sys.argv[2] if len(sys.argv) > 2 else "Plot"

with open(path) as f:
    xlabel, ylabel = f.readline().rstrip("\n").split("\t")[:2]

data = np.loadtxt(path, delimiter="\t", skiprows=1, ndmin=2)
x, y = data[:, 0], data[:, 1]

plt.plot(x, y)
plt.xlabel(xlabel)
plt.ylabel(ylabel)
plt.title(title)

out = path + ".png"
plt.savefig(out, dpi=300, bbox_inches="tight")
print("Plot saved to", out)
```

# tsv to latex table

Converts a delimited file (tab by default) into a left-aligned LaTeX `tabular` on stdout.

```bash
#!/usr/bin/env bash

usage() {
    cat <<EOF
Usage: ${0##*/} [-h|--help] FILE [SEPARATOR]

Convert a delimited text file into a LaTeX tabular environment.
The first line sets the number of columns, and all columns are left-aligned.

Arguments:
  FILE         Input file (required)
  SEPARATOR    Field separator (default: tab)

Options:
  -h, --help   Show this help message and exit

Examples:
  ${0##*/} data.tsv
  ${0##*/} data.csv ','
  ${0##*/} data.txt ';' > table.tex
EOF
}

case "$1" in
    -h|--help)
        usage
        exit 0
        ;;
    "")
        usage >&2
        exit 1
        ;;
esac

if [[ ! -r "$1" ]]; then
    echo "Error: cannot read file '$1'" >&2
    exit 1
fi

sep="${2:-$'\t'}"
awk -F"$sep" '
NR == 1 {
    printf "\\begin{tabular}{"
    for (i = 1; i <= NF; i++) printf "l"
    print "}"
    print "\\hline"
}
{
    printf "%s", $1
    for (i = 2; i <= NF; i++)
        printf " & %s", $i
    print " \\\\"
}
END {
    print "\\hline"
    print "\\end{tabular}"
}
' "$1"

```

# vimr inspired by [vimv](https://github.com/thameera/vimv)

Lists files in your editor; every line you delete is removed from disk. Aborts if a surviving line was edited or the buffer was emptied. `-p` also prunes empty directories.
```bash
#!/usr/bin/env bash
# vimr — edit a recursive file list in $EDITOR; any line you delete, the file is removed.
# Usage: vimr [-p] [dir | file...]
#   -p   also prune directories left empty by the deletions (dir mode only)
# With zero args or one directory arg, lists that directory recursively (as
# before). With file arguments (e.g. `vimr *.pdf`), lists exactly those
# files, non-recursively; any directory among the arguments is skipped.
# Only delete whole lines. Any surviving line that doesn't match an original
# file aborts the run (guards against typos); there is no rename.

set -euo pipefail

prune=0
if [ "${1:-}" = "-p" ]; then prune=1; shift; fi

editor=${EDITOR:-vim}

tmp=$(mktemp) || exit 1
trap 'rm -f "$tmp"' EXIT

if [ "$#" -eq 0 ] || { [ "$#" -eq 1 ] && [ -d "$1" ]; }; then
    # Dir mode: recursive listing of one directory.
    root=${1:-.}

    # Newlines in filenames would desync the line<->file mapping.
    if ( cd "$root" && find . -type f -name '*'$'\n''*' -print -quit | grep -q . ); then
        echo "vimr: refusing to run — filename with a newline present." >&2
        exit 1
    fi

    ( cd "$root" && find . -type f -not -path './.git/*' | sed 's|^\./||' | sort ) > "$tmp"
    prefix="$root/"
else
    # List mode: exactly the given file arguments, non-recursive.
    prune=0
    prefix=""

    for f in "$@"; do
        case "$f" in
            *$'\n'*)
                echo "vimr: refusing to run — filename with a newline present." >&2
                exit 1
                ;;
        esac
        if [ -d "$f" ]; then
            continue
        elif [ -f "$f" ]; then
            printf '%s\n' "$f"
        else
            echo "vimr: no such file: $f" >&2
        fi
    done | sort -u > "$tmp"
fi

if [ ! -s "$tmp" ]; then
    echo "vimr: no files"
    exit 0
fi

mapfile -t before < "$tmp"
"$editor" "$tmp"
mapfile -t after < "$tmp"

# Guard against an accidentally emptied buffer wiping everything.
if [ "$(grep -c '[^[:space:]]' "$tmp" || true)" -eq 0 ]; then
    echo "vimr: file list emptied — aborting, nothing deleted." >&2
    exit 1
fi

declare -A orig
for f in "${before[@]}"; do
    [ -n "$f" ] && orig["$f"]=1
done

# Guard: every surviving line must be an untouched original line.
declare -A keep
for f in "${after[@]}"; do
    f=${f%%$'\r'}
    [ -n "$f" ] || continue
    if [ -z "${orig[$f]:-}" ]; then
        echo "vimr: line not in original list: $f — aborting, nothing deleted." >&2
        exit 1
    fi
    keep["$f"]=1
done

deleted=0 kept=0
for f in "${before[@]}"; do
    [ -n "$f" ] || continue
    if [ -n "${keep[$f]:-}" ]; then
        kept=$((kept + 1))
    else
        rm -f -- "$prefix$f"
        printf 'deleted: %s\n' "$f"
        deleted=$((deleted + 1))
    fi
done

if [ "$prune" -eq 1 ]; then
    find "$root" -mindepth 1 -type d -empty -delete 2>/dev/null || true
fi

echo "vimr: $deleted deleted, $kept kept."
```

# run a command after a pid exits

Waits until the given process is gone, then runs the command.
```bash
#!/usr/bin/env bash
# afterpid PID cmd [args...]
[ $# -ge 2 ] || { echo "usage: ${0##*/} pid cmd [args...]" >&2; exit 1; }
pid=$1; shift
while [ -e "/proc/$pid" ]; do sleep 5; done
exec "$@"
```

# weather in the terminal

Shows the wttr.in forecast for a place, picked with fzf if not given.
```bash
#!/usr/bin/env bash
# wttr [place]; with no argument, pick from a list with fzf ("Auto" = by IP)
loc="${*:-$(printf 'Delhi\nAarhus\nAuto (my IP)\n' | fzf)}"
[[ -n $loc ]] || exit 1
[[ $loc == Auto* ]] && loc=$(curl -s ipinfo.io/loc)
curl -s "https://wttr.in/${loc// /+}"
```

# mount / unmount removable drives with fzf (needs udiskie)

`mm` lists unmounted partitions and mounts the chosen one. `um` unmounts a drive under `/run/media/$USER` so it is safe to remove.
```bash
#!/usr/bin/env bash
# mm: mount an unmounted partition
sel=$(lsblk -rpno NAME,TYPE,MOUNTPOINT,SIZE,LABEL |
  awk '$2=="part" && $3=="" {print $1, $4, $5}' |
  fzf --prompt "Mount: ") || exit
udiskie-mount "${sel%% *}" && printf 'Mounted successfully.\n%s\n' "$sel"
```
```bash
#!/usr/bin/env bash
# um: unmount a drive under /run/media/$USER
dev=$(ls "/run/media/$USER" | fzf --prompt "Unmount: ") || exit
udiskie-umount "/run/media/$USER/$dev" &&
  printf 'Unmounted successfully.\n%s safe to remove.\n' "$dev"
```

# rename pdfs after their Title metadata

Renames each PDF to its embedded Title (spaces become `_`), asking before every rename and before overwriting.
```bash
#!/usr/bin/env bash
# pdfr file.pdf...  (asks before every rename; needs pdfinfo)
for f in "$@"; do
    [[ ${f,,} == *.pdf && -f $f ]] || { echo "Not a PDF: $f" >&2; exit 1; }
done

yn() { [[ $REPLY =~ ^[yY]([eE][sS])?$ ]]; }

for f in "$@"; do
    title=$(pdfinfo "$f" 2>/dev/null | sed -n 's/^Title:[[:space:]]*//p')
    [[ -n $title ]] || { echo "No title: $f"; continue; }
    new="${title// /_}.pdf"

    read -rp "Rename \"$f\" -> \"$new\"? [y/N] "
    yn || continue
    if [[ -e $new ]]; then
        read -rp "\"$new\" exists. Replace? [y/N] "
        yn || continue
    fi
    mv -f -- "$f" "$new"
done
```

# video to gif

Converts a video to a 720px-wide, 15 fps gif with a generated palette.
```bash
#!/usr/bin/env bash
# vgif in.mp4 [out.gif]   (two-pass palette for decent colours)
[ -f "$1" ] || { echo "usage: ${0##*/} in.mp4 [out.gif]" >&2; exit 1; }
ffmpeg -i "$1" \
  -vf "fps=15,scale=720:-1:flags=lanczos,split[s0][s1];[s0]palettegen[p];[s1][p]paletteuse" \
  "${2:-${1%.*}.gif}"
```

# boomerang gif (plays forward, then backward)

Like `vgif`, but the gif plays forward then backward in a loop.
```bash
#!/usr/bin/env bash
# vgif2 in.mp4 [out.gif]
[ -f "$1" ] || { echo "usage: ${0##*/} in.mp4 [out.gif]" >&2; exit 1; }
ffmpeg -i "$1" \
  -filter_complex "[0:v]fps=15,scale=720:-1:flags=lanczos,split[a][b];[b]reverse[rev];[a][rev]concat=n=2:v=1,split[c][d];[c]palettegen[p];[d][p]paletteuse" \
  -loop 0 "${2:-${1%.*}.gif}"
```

# awk one-liners: pick a column, sum a column

`field` prints one column of stdin; `total` sums one column.
```bash
#!/usr/bin/env bash
# field N [sep] < file    -> print column N (default 1)
awk -F "${2:- }" "{ print \$${1:-1} }"
```
```bash
#!/usr/bin/env bash
# total N [sep] < file    -> sum of column N (default 1)
awk -F "${2:- }" "{ s += \$${1:-1} } END { print s+0 }"
```

# grep a word through files, pick one with fzf, open it

`sif` greps text files for a word and opens the pick in vim; `sip` does the same for PDFs and opens them in zathura.
```bash
#!/usr/bin/env bash
# sif word [paths...]   text files -> vim
word=$1; shift
grep -r -i -l -- "$word" "$@" | fzf --preview='cat {}' | xargs -r vim
```
```bash
#!/usr/bin/env bash
# sip word [paths...]   pdfs -> zathura (needs pdfgrep)
word=$1; shift
f=$(pdfgrep -r -i -l -- "$word" "$@" | fzf) && zathura "$f"
```

# new date-stamped file

Opens a new file named `MMDD_<name>` in `$EDITOR`.
```bash
#!/usr/bin/env bash
# mk some name  ->  opens MMDD_some_name in $EDITOR
name=${*// /_}
exec "${EDITOR:-vim}" "$(date +%m%d)_$name"
```

# format and lint python with ruff and mypy

`fmt` runs ruff format and `ruff check --fix`; `lint` runs ruff check and mypy.
```bash
#!/usr/bin/env bash
# fmt [paths...]
ruff format "${@:-.}" && ruff check --fix "${@:-.}"
```
```bash
#!/usr/bin/env bash
# lint [paths...]
ruff check "${@:-.}" && mypy "${@:-.}"
```

# jupyter notebook to sage script

Converts a `.ipynb` notebook into a `.sage` script.
```bash
#!/usr/bin/env bash
# jn2sage notebook.ipynb  ->  notebook.sage
jupyter-nbconvert --to script "$1" &&
  mv "${1%.ipynb}.py" "${1%.ipynb}.sage"
```

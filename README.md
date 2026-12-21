## find

| № | Решение |
|---:|:---|
| 1 | `find . -type f` |
| 2 | `find . -type f -name '*.log'` |
| 3 | `find . -type f -iname '*.log'` |
| 4 | `find . -type f -size +10M` |
| 5 | `find . -type f -name '*.log' -mtime -7` |
| 6 | `find . -type f \( -name '*.csv' -o -name '*.json' \)` |
| 7 | `find . -type f -name '*.log' ! -name 'debug*'` |
| 8 | `find . -type f -name '*.log' -size +5M -mtime -3` |
| 9 | `find . -type f -name '*.tmp' -mtime +30 -delete` |
| 10 | `find . -type f -name '*.log' -size +10M -exec du -h --apparent-size {} +` |

## grep

| № | Решение |
|---:|:---|
| 1 | `grep 'ERROR' app.log` |
| 2 | `grep -i 'error' app.log` |
| 3 | `grep -n 'ERROR' app.log` |
| 4 | `grep -c 'ERROR' app.log` |
| 5 | `grep -v 'DEBUG' app.log` |
| 6 | `grep -E 'ERROR\|WARN' app.log` |
| 7 | `grep -iw 'error' app.log` |
| 8 | `grep -rn 'ERROR' ./logs` |
| 9 | `grep -r --include='*.log' 'ERROR' ./logs` |
| 10 | `grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log` |

## wc

| № | Решение |
|---:|:---|
| 1 | `wc -l app.log` |
| 2 | `wc -w article.txt` |
| 3 | `wc -c data.txt` |
| 4 | `wc -m text.txt` |
| 5 | `wc -l app.log error.log access.log` |
| 6 | `grep 'ERROR' app.log \| wc -l` |
| 7 | `sort users.txt \| uniq \| wc -l` |
| 8 | `find . -type f -printf '.\n' \| wc -l` |
| 9 | `find ./logs -type f -name '*.log' -printf '.\n' \| wc -l` |
| 10 | `grep -rh --include='*.log' 'ERROR' ./logs \| wc -l` |

## uniq

| № | Решение |
|---:|:---|
| 1 | `uniq users.txt` |
| 2 | `sort users.txt \| uniq` |
| 3 | `sort users.txt \| uniq -c` |
| 4 | `sort users.txt \| uniq -d` |
| 5 | `sort users.txt \| uniq -u` |
| 6 | `sort -f users.txt \| uniq -i` |
| 7 | `sort users.txt \| uniq -c \| sort -nr` |
| 8 | `sort users.txt \| uniq -c \| sort -nr \| head -n 5` |
| 9 | `awk '{print $1}' access.log \| sort \| uniq -c` |
| 10 | `grep 'ERROR' access.log \| awk '{print $1}' \| sort \| uniq -c \| sort -nr \| head -n 5` |

## sort

| № | Решение |
|---:|:---|
| 1 | `sort users.txt` |
| 2 | `sort -r users.txt` |
| 3 | `sort -n numbers.txt` |
| 4 | `sort -nr numbers.txt` |
| 5 | `sort -u users.txt` |
| 6 | `sort -k3,3n employees.txt` |
| 7 | `sort -t ',' -k3,3n employees.csv` |
| 8 | `sort -h files.txt` |
| 9 | `grep 'ERROR' app.log \| awk '{for(i=1;i<NF;i++) if($i=="ERROR"){print $(i+1); break}}' \| sort \| uniq -c \| sort -nr` |
| 10 | `awk '{print $1}' access.log \| sort \| uniq -c \| sort -nr \| head -n 5` |

## sed

| № | Решение |
|---:|:---|
| 1 | `sed 's/localhost/127.0.0.1/' config.txt` |
| 2 | `sed 's/ERROR/CRITICAL/g' config.txt` |
| 3 | `sed '/DEBUG/d' app.log` |
| 4 | `sed -n '/ERROR/p' app.log` |
| 5 | `sed -n '10,20p' app.log` |
| 6 | `sed '/^$/d' data.txt` |
| 7 | `sed '/^#/d' data.txt` |
| 8 | `sed -i 's/^PORT=8080$/PORT=9090/' conf.conf` |
| 9 | `sed 's/^[[:blank:]]*//' data.txt` |
| 10 | `sed -e '/^[[:space:]]*#/d' -e '/^[[:space:]]*$/d' config.conf > clean.conf` |

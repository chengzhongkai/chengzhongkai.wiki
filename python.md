# 字符统计
```py

# ---------  read ------------------------
str_src = "# Removing duplicates by first changing to a set and then back to a list"
with open('source.txt', 'r', encoding='shift_jis') as f: # or utf-8 utf-8-sig
    str_src = f.read()

#-----------　aggregate　------------------
str_dic = sorted(list(set(str_src)))

# --------- write ------------------------
print(''.join(str_dic))
with open('dict.txt', 'w', encoding='shift_jis') as f: # or utf-8 utf-8-sig
    f.write(''.join(str_dic))

```
# 字符统计
[常用漢字一覧](https://ja.wikipedia.org/wiki/%E5%B8%B8%E7%94%A8%E6%BC%A2%E5%AD%97%E4%B8%80%E8%A6%A7)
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
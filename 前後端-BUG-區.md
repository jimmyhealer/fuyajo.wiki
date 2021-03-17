# 後端BUG存放地

***

* 題目修改上傳題目測資，judgeserver 不給改 test_case 資料夾 chmod
```python
test_case_id = rand_str()
test_case_dir = os.path.join(settings.TEST_CASE_DIR, test_case_id)
os.mkdir(test_case_dir)
# os.chmod(test_case_dir, 0o710)
```
```python
# for item in os.listdir(test_case_dir):
#     os.chmod(os.path.join(test_case_dir, item), 0o640)
```

我這邊都先註解掉，不知道怎麼修BUG。
看起來不會有問題，可能有安全性問題??

***
# 前端BUG存放地
***
## Highlight Bug
when use anchor link, it will translate code classname to meta(?).
so, the highlight.js/lib/cpp.js line: 101、175、188, all to comment.

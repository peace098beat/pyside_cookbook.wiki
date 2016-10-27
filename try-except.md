```python
try:
    
    ...

except Exception as e:
    print("type:{}".format(str(type(e))))
    print("args:{}".format(str(e.args)))
    print("msg:{}".format(e.message))
    print("e:{}".format(str(e)))
```
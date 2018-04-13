```
@yorm.attr(var1=yorm.types.Integer)
@yorm.attr(var2=yorm.types.Integer)
class Foo:

    def __init__(self, var1=42):
        self.var1 = var1
        self.var2 = 1

@yorm.attr(foo=Foo)
@yorm.attr(var=yorm.types.String
@yorm.sync("files/{self.name}.yml")
class Bar:

    def __init__(self, name):
        self.name
        self.var = var
        self.foo = Foo()

```
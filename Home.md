Python Iterator with tuple

class MyNumbers:

  def __iter__(self):
    self.a = 0
    return self

  def __next__(self):
    tup1 = (12, 34.56,20);
    x = self.a
    self.a += 1
    return tup1[x]
    
myclass = MyNumbers()
myiter = iter(myclass)

print(next(myiter))
print(next(myiter))
print(next(myiter))

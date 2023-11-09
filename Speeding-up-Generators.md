Thanks to the power of SageMath, this is a very tempting pattern:

```python
# generator.sage
class Generator(BaseGenerator):
    def data(self):
        x = var("x")

        a,b = sample(range(2,10),2)

        f = sin(a*x)/(b*x)

        lim = limit(f, x=0)

        return {
            "f": f,
            "lim": lim,
        }
```

```xml
<?xml version='1.0' encoding='UTF-8'?>
<!-- template.xml -->
<knowl mode="exercise" xmlns="https://spatext.clontz.org" version="0.2">
    <content>
        <p>Find the limit: <m>\lim_{x\to 0} {{f}}</m></p>
    </content>
    <outtro>
        <p><m>{{lim}}</m></p>
    </outtro>
</knowl>
```

BUT. By doing Math™, you can drastically speed the generaiton step up:


```python
# generator.sage
class Generator(BaseGenerator):
    def data(self):
        x = var("x")

        a,b = sample(range(2,10),2)

        f = sin(a*x)/(b*x)

        # nah fam, don't do this:
        # lim = limit(f, x=0)

        # instead, do this:
        lim = Integer(a)/b    # Integer(a) prevents float arithmetic

        return {
            "f": f,
            "lim": lim,
        }
```

In particular, while you *can* use SageMath functions like `limit`, `diff`, and so on,
if you know the function you're manipulating, generating exercises will be quicker if you
write out the known limit/derivative symbolically than rely on SageMath to do the math for you.

According to [this test][0] you might speed up your code by over three orders of magnitude...

[0]: https://sagecell.sagemath.org/?z=eJyNUcGKwjAQvQv-Q8hpslSrHgU_YA970qMg0zrpBpo0pHHpsvjvO2lwV3sQCQxk3nvz5iXG-i5EEY2l-Ww-w6ISO9Gj9S1BQNcQbIr1ShUbleCBwS8MIAc53nUiGwf4NqgSKq6pm44PxkWQF0Yb0RprIqisiaZmVTJcegr6VHcXFynACDKTwczXhRh2q6zpnmiyFWvUqD9Ri76nxO_qBbvdGFoeeIDI8Hkrfv7J1_7ojk7-bT_Z32L8hMPH6wHeudFwC1VZTVd8miY5vR7gjj1NcFPsPdFZGFcHQp5ZfYvHSA_PUN4N3C7X-srf_Av8LKXe&lang=sage&interacts=eJyLjgUAARUAuQ==
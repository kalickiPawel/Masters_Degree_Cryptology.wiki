### Q1.1: What is the maximum lenght of the messge which you can sign using this algorithm? ###
<p>Maximum length is equal with the value of the module N.</p>

***

### Q1.2: How long is time of signing and signature validation for different module values? ###
| Module values | PlainRSA: Time [s] | FDH-RSA: Time [s] |
|:----------:|:-------------:|:-------:|
| 2048 |  0.1971863906 |  0.2252313296 |
| 3072 |  0.6860690117 |  0.6813195546 |
| 4096 |  1.4349672794 |  1.6158330441 |
| 7680 |  11.823825240 |  10.683252255 |

***

### Q1.3: How is an example number consisting of 4096 bits and how large is the number? ###
<p>An example is: 1031052878553841512056987032846268677403180141839346478529901968960128781379926060583435129559473208287173312515147041559239296820849147259817093463545151339131284513135213765059755874322364375480902369251538068138939542303424062642863447637383825170609686279871039084726407687910596457657250232478562799549990881869169177701064673152097404927719859161991298777892218420651899913458147062445857715121234491394994636653104270783829478883473934351536857910400529464757985709246436866698790368215673216658379239218658012083206389909875716856221038132260948508649823813372137327604596986659831307644162657933989075144636114607633349274191544019095705477037585217159736934995338140904683975842220222140630496628346704147587644915635298224391777472297029259991720364110071214712713357135539886436050174238937456490408134760780822141854635150767285079810017932217229321568287007941377218002642007916536766404689335612120996683035109745531632934314807161627749678357595934579880602224100043414850332737121106038489426476909527318782264983533687114051475311472651852144298869343700005597257438794167133196543516627991413155584000253103447785118702015969690023251470261743317448630130787374839507088154197042949319671298287778700700615391840991</p>
<p>The length of this number is equal 1234</p>

***

### Q1.4: How the public key value is determined? ###
<p>Public key value is calculate using two large prime numbers similar in length (<b>p</b> and <b>q</b>) generated so randomly as is that possible. Then the key is obtained based on the equation <b>mod((p-1)*(q-1))</b>. The product of <b>p</b> and <b>q</b> is the part of the key marked with the letter <b>N</b>.</p>

<b>This program to generate public key use modular multiplicative inverse function.</b>

<p>Below presenting declaration of variables (public key is generated with method mod_inv()):</p>

```python
n = p * q
e = 65537
phi = (p - 1) * (q - 1)
d = mod_inv(e, phi)
```

<p>Below is located example with implementation of modular multiplicative inverse function:</p>

```python
def mod_inv(self, a, m):
    g, x, y = self.euclidean_algorithm(a, m)
    if g != 1:
        raise Exception('modular inverse does not exist')
    else:
        return x % m
```

<p>For function above is needed euclidean algorithm:</p>

```python
def euclidean_algorithm(a, b):
    if a == 0:
        return b, 0, 1
    else:
        g, y, x = euclidean_algorithm(b % a, a)
        return g, x - (b // a) * y, y
```

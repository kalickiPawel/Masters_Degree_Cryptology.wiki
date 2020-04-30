**1. no-message attack**
<p>Generated random signature <b>s</b> and calculated <b>m = s^e mod N</b>. On the output is received the pair <b>(s,&#160;m)</b> - signature, message - generated despite not using the private key.</p>

**2. Uzyskanie klucza dla m = m1\*m2 mod N**
<p>Adwersarz wybierał dwie wiadomości m1, m2 takie, że m = m1*m2 mod N. Następnie uzyskał podpisy dla wiadomości m1, m2 odpowiednio s1 i s2. Adwersarz obliczył podpis dla m jako s = s1*s2 mod N.</p>

**3. Atak na szyfrowanie z wykorzystaniem RSA.**
<p>Dany jest szyfrogram 2829246759667430901779973875(zapis dziesiętny). Został on zaszyfrowany algorytmem PlainRSA z kluczem publicznym e=3 oraz

N=74863748466636279180898113945573168800167314349007339734664557033677222985045895878321130196223760783214379338040678233908010747773264003237620590141174028330154012139597068236121542945442426074367017838349905866915120469978361986002240362282392181726265023378796284600697013635003150020012763665368297013349

Odszyfrowano wiadomość (uzyskano odszyfrowane liczby dziesiętne a następnie zamieniono na zapis szesnastkowy oraz odczytano litery z tablicy ASCII).</p>

**4. Håstad's  broadcast  attack**
<p>Zademonstrowano działanie ataku o nazwie Håstad's  broadcast  attack na schemat PlainRSA, w którym ta sama wiadomość była szyfrowana różnymi kluczami publicznymi trzykrotnie, przy czym każdy z tych kluczy był taki sam i wynosił e=3, a moduły N1, N2, N3 były różne.</p>
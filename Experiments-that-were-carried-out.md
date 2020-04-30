**1. no-message attack**
<p>Generated random signature <b>s</b> and calculated <b>m = s^e mod N</b>. On the output is received the pair <b>(s,&#160;m)</b> - signature, message - generated despite not using the private key.</p>

**2. Obtaining the key for m = m1\*m2 mod N**
<p>The adversary chose two messages - <b>m1, m2</b> - that kind of <b>m = m1 * m2 mod N</b>. <br>Then he obtained signatures for messages <b>s1</b> and <b>s2</b>, respectively. <br> The adversary calculated the signature for <b>m</b> using a <b>s = s1 * s2 mod N</b>.</p>

**3. Attack on encryption using RSA.**
<p>The given ciphertext is 2829246759667430901779973875(decimal notation). It has been encrypted with the PlainRSA algorithm with a public key e=3 and

N=74863748466636279180898113945573168800167314349007339734664557033677222985045895878321130196223760783214379338040678233908010747773264003237620590141174028330154012139597068236121542945442426074367017838349905866915120469978361986002240362282392181726265023378796284600697013635003150020012763665368297013349

Decrypted the message (obtained the decrypted decimal numbers then converted to hexadecimal notation and were read letters from the ASCII table).</p>

**4. Håstad's  broadcast  attack**
<p>There was demonstrated the attack called Håstad's broadcast attack on the PlainRSA scheme, in which the same message was encrypted with different public keys three times, each of these keys was the same and was <b>e = 3</b>, and modules <b>N1</b>, <b>N2</b>, <b>N3</b> were different.</p>
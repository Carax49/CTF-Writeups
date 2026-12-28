# Stale Cookies

**Author**: carax49<br>
**Date**: 2026-12-27

## Overview

- Category: Web
- Author: Halo
- Description:

```text
https://idkthectf-stale-cookies.chals.io/
```

## Solution

I opened the website and saw that it is a site that sells cookies.

![alt text](images/image.png)

![alt text](images/image-1.png)

But we all know the cookies here are not the tasty kind, right? :)

I went to the login page and tried a few common credentials, but none of them worked.

![alt text](images/image-2.png)

I scrolled down and noticed a link in the footer that goes to `Staff kitchen`.

![alt text](images/image-3.png)

I clicked it and was redirected to:

```txt
https://idkthectf-stale-cookies.chals.io/admin
```

I did not have access because I was logged in as the `guest` account.

![alt text](images/image-4.png)

I checked quickly in dev tools. Sure enough, I was already given a cookie for the `guest` account, and its value looks pretty random:

![alt text](images/image-5.png)

The cookie value is:

```txt
3678634775818427537204321054769393106883549627692341266405123993276498125029337489979444062427780587654056114045617401696636170344514906148026818823289797970045848166961380328578602752608388984437702271753549631366249277306043043942704309528849943567126609517066391938264412868884491130410001079775686692660395373276912282358457756273088693375412451930105357250402336442750048631292073
```

Next, I checked a file that I look at in almost every CTF web challenge: `/robots.txt`.

The reason is that `robots.txt` lists the endpoints that search bots should not visit, and in many challenges it contains useful clues.

I visited:

```txt
https://idkthectf-stale-cookies.chals.io/robots.txt
```

And I got:

```txt
User-agent: *
Disallow: /admin
Disallow: /flag
```

Two endpoints are disallowed: `/admin` and `/flag`. The `/admin` endpoint is the `Staff kitchen` I checked earlier, and I did not have access to it. I'll check the `/flag` endpoint next.

```txt
https://idkthectf-stale-cookies.chals.io/flag
```

And I got:

```json
{
  "flag": "nope. but since you asked nicely, here's how we bake our cookies",
  "recipe": "cookie = ((int.from_bytes(base64(session_json), 'big') ^ xor_key) * multiplier) % modulus",
  "xor_key": "35341521861937235733849318400999656064604356390271799997348150712339259650326971802171106790618918724992370703063144136334652292100754771020573946252925788634905489223277405996091823139674617055409534853588294015367362559487727468840252363116927203203897347958043900153051821272622558022589911599920232167902",
  "multiplier": "6128986361336682059488387370452291685341769203327517698955242615158372698576187878661572160011335443600062017447182510781176246146279082629413041393315856879024970704235818389899685621144524265834950569342573889233236008443071301819919920107882885692849557192074431583070186562171198105671731327229610960243216914808800349380351390146761526029912814060678944802559223080895338186667330",
  "modulus": "10407932194664399081925240327364085538615262247266704805319112350403608059673360298012239441732324184842421613954281007791383566248323464908139906605677320762924129509389220345773183349661583550472959420547689811211693677147548478866962501384438260291732348885311160828538416585028255604666224831890918801847068222203140521026698435488732958028878050869736186900714720710555703168729087"
}
```

This is extremely valuable information. It tells me how to create the cookie!

I knew it. `robots.txt` is always worth checking :D

Reading the `/flag` response carefully, I can tell this is not the real flag. The message `nope. but since you asked nicely...` is a joke. But the `recipe` and the parameters give the exact way the server builds the cookie. This is what I need to exploit.

### 1. How the cookie is created

From the `recipe`, the cookie is built with these steps, where `session_json` is the JSON string that stores the login state:

1. Base64-encode `session_json`.
2. Convert that base64 string into a large integer, read as big-endian (`int.from_bytes(..., 'big')`).
3. XOR this integer with `xor_key`.
4. Multiply the result by `multiplier`.
5. Take the result modulo `modulus`. This is the cookie.

Short version:

```txt
cookie = ((int(base64(session_json)) ^ xor_key) * multiplier) mod modulus
```

Every step can be reversed, so I can go from the cookie back to `session_json`, and I can also make a cookie for any JSON I want.

### 2. Decoding the guest cookie

To reverse the steps:

```python
t = (cookie * pow(multiplier, -1, modulus)) % modulus
x = t ^ xor_key
raw = x.to_bytes((x.bit_length() + 7) // 8, 'big')
session_json = base64.b64decode(raw).decode()
```

The result:

```txt
eyJ1c2VyIjogImd1ZXN0IiwgImFkbWluIjogZmFsc2V9
```

Decoding the base64 gives:

```json
{"user": "guest", "admin": false}
```

To make sure I got it right, I encoded `{"user": "guest", "admin": false}` using the same formula and got the original cookie value back.

### 3. Forging the admin cookie

The guest cookie has two fields: `user` and `admin`. I only need to change them to `admin` and `true`, then run the same encoding process again:

```json
{"user": "admin", "admin": true}
```

Base64 of the string above:

```txt
eyJ1c2VyIjogImFkbWluIiwgImFkbWluIjogdHJ1ZX0=
```

The matching cookie:

```txt
4568985663905142651430036753876686411058296869719955393638973319714129162777367433794405888882201882185501243469625578752886101282206750080130103258652028432851004989237656763308906395288922958105322689514395990340285744500535139920993975193555604896612969117136431900834817406639264851748943056317921800194195855250812586362521638349337248440574104737865575636195085290683357246164454
```

At this point I have a forged admin cookie that is structurally valid. Next, I replace the guest cookie value in my browser with this one and visit `/admin`.

![alt text](images/image-6.png)

This time it worked! I got into the staff page and saw something that looks like a flag:

```txt
idk{REDACTED_this_page_is_from_the_cache}
```

But this flag looks kind of fake xD. I tried submitting it and, as expected, it was Incorrect :vvv.

It's only a fake flag, but it gives me a clue:

```txt
this_page_is_from_the_cache
```

And yes, in the top right corner, I can see this text:

```text
Page generated 24 Dec 2025, 00:45 UTC
```

So my task now is to find the current version (12/2026) of this page. I opened Burp Suite to look at the HTTP request and response in detail.

![alt text](images/image-7.png)

Now I understand. Looking at the response headers, I see:

`X-Cache: HIT`: the CDN/reverse proxy returned a saved copy and did not ask the backend.

`X-Cache-Key: /admin?`: the cache key is based only on the path and query string, not the cookie. So my request, even with the admin cookie, matched the old `/admin` entry that was cached earlier, and I got back the old `/admin` page.

Simply put, the page I got was an old cached copy, not a new response from the server!

The fix is simple. I just need to add any query string to the URL so the `X-Cache-Key` no longer matches `/admin?`.

I did it directly in the browser so I could see the result clearly. I added `?x` to the end of the URL:

```txt
https://idkthectf-stale-cookies.chals.io/admin?x
```

![alt text](images/image-8.png)

And there it is, I got a new response from the server! The top right corner now says:

```txt
Page generated 26 Dec 2026, 08:11 UTC
```

And I got the real flag xD

```txt
idk{c00k1e_m0nst3r_4t3_th3_st4l3_c4ch3}
```
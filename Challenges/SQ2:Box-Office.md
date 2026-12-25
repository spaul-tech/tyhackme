


Download the mp4 file, then heard the audio, found nothing suspicious.

First saw what type of file it actually is, as sometimes it's metadata are scrambled.

```bash
$ file challenge-1794812965658.mp4
challenge-1794812965658.mp4: ISO Media, MP4 Base Media v1 [ISO 14496-12:2003]
```

So this is a valid mp4 file.

Then saw what strings of the code are present.

Did `strings challenge-1794812965658.mp4` , then saw a suspicious hex encoding.

<img width="1920" height="856" alt="secret-message" src="https://github.com/user-attachments/assets/2739190b-b067-4cfe-9b6b-b3fbb51c6dc6" />

>A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.

The video is not just a video. Its first bytes have been deliberately modified or repurposed to hide another file.  

>Strike the head from the reel, sixty-four runes overwrite

This is the most important line.
- Strike the head = replace the first bytes of the MP4.
- Sixty-four runes = 64 hexadecimal characters? More precisely, 64 bytes are overwritten.
- The hexadecimal string following the poem provides those replacement bytes.

>and the elf beneath wakes to greet you tonight.

The hidden file is an ELF executable (Executable and Linkable Format), the standard executable format on Linux.

Gave the hex encoding at cyberchef, and saw it's actually decoding to ELF , which the poem told.

<img width="1536" height="740" alt="cyberchef-elf" src="https://github.com/user-attachments/assets/7c4e5d89-914e-4fe9-b140-887746e13b9f" />

By the hexadecimal string , it gives a 64-byte ELF header.

So first we'll create the header by:
```bash
echo '7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000' | xxd -r -p > header.bin
```
Then take a copy of the original mp4 file.
```bash
cp challenge-1794812965658.mp4 yeti_lmao
```

Then replace the first 64 bytes of the original MP4:
```bash
dd if=header.bin of=yeti_lmao bs=64 count=1 conv=notrunc status=none
```

|Part |	Meaning|
|---|---|
|dd	| Copy data at the byte level|
|if=header.bin|	Input file (source)|
|of=yeti_lmao|	Output file (destination)|
|bs=64|	Block size = 64 bytes|
|count=1	|Copy exactly one block|
|conv=notrunc	|Don't truncate the destination file|
|status=none	|Suppress progress/statistics output|

Next give executable permission:
```bash
chmod +x yeti_lmao
```
Then check is it really changed to |ELf:
```bash
$ file yeti_lmao                  
yeti_lmao: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header
```
You should get this output.

Then run it by: `./yeti_lmao`

You'll see this Sokoban-style puzzle.

<img width="1920" height="860" alt="puzzle" src="https://github.com/user-attachments/assets/47d81179-4045-41ea-9a8c-68fcc6a0a963" />

After solving it correctly you'll know the exact syntax of characters.

To solve this much faster, I made a direct copy paste for you:
```text
waasaawwwdwddsdddddsdsaadwwaaaaawaasasdassddwdddwsaaasaawwwdwddsddwddsdssaaddwwwaaasaawaassassddwddsdwdddwwwaaasdwddsssaaawsdddwwwaasassaaasaawwwdwddsswwaassassddwddsdwdddwwwaasaadwdddsssaaaaawwddddaaaassddwsaawwddssaaasaawwddsdddwwaasasddsdwwwdassdddwwssaaawwddwdasaassdddww
```

Just copy this and paste it in your terminal, the puzzle will be solved.



## Gobuster - Directory brute-forceing using predefined available wordlists

<img width="1277" height="796" alt="image" src="https://github.com/user-attachments/assets/10e04181-4ab7-45c5-aa97-42732ee1d9ce" />

<img width="1042" height="547" alt="image" src="https://github.com/user-attachments/assets/482d0119-ef61-4f28-aa66-e315c4338e3a" />

<img width="1000" height="751" alt="image" src="https://github.com/user-attachments/assets/9983aa67-bfe3-4c5e-a8b4-3b51d4e9bdf3" />

<img width="943" height="812" alt="image" src="https://github.com/user-attachments/assets/54e4be04-af6f-439a-8867-c0241fd29f0a" />

<img width="1587" height="697" alt="image" src="https://github.com/user-attachments/assets/b708cd26-f95a-4b78-a2a5-897e3f10a643" />

gobuster dir -u http://10.82.108.149 -w /usr/share/wordlists/dirb/common.txt (To check all paths hidden ptahs for webistes)

gobuster dir -u http://10.82.108.149 -w /usr/share/wordlists/dirb/common.txt -x env (Tocheck hidden env files for secrest exposion)

pass your domain here or public ip 

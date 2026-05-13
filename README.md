Aapne jo script bheji, uska jo README.md file maine banaya tha, ab aap usme Permission (license), YouTube channel, aur Instagram URL add karna chahte hain. Aur saath hi ye bhi batana chahte hain ki us .md file ko kaise open karein. 👇

Neeche updated Markdown file ready hai – isme maine Credits/Permission, Social Links aur MD File Open karne ke instructions daal diye hain. Aap apni links daal kar ise directly use kar sakte hain.

---

🌐 LOCALHOST TO PUBLIC URL TOOL

```
       /\_____/\    ==========================================
      /  o   o  \      🌐 LOCALHOST TO PUBLIC URL TOOL 🌐
     ( ==  ^  == )  ==========================================
      )         (
     (           )  [+] Direct Link (No Ads / No Warning)
    ( (  )   (  ) ) [+] Powered by localhost.run
   (__(__)___(__)_) [!] Termux Special Edition
```

👨‍💻 Permission / License

✅ Is tool ka koi strict license nahi hai – aap freely use kar sakte ho!
🔹 YouTube video banayein, Instagram reel/share karein – bas credit de dena (script author ya source ka naam dal dena).
🔹 Agar improve karo toh community ke saath share karo.
🔹 Is script ko edit, modify, fork, redistribute karna allowed hai.
🔸 Commercial use bhi kar sakte ho (bas original credit rakhna optional).

---

🔗 Social Links

📺 YouTube Channel:
→ https://www.youtube.com/@hacker_hari_x1
(Yahan apna real channel link daalein)

📸 Instagram:
→ https://www.instagram.com/x_.end._?igsh=MWlibzZoOXpwMzBvcA==
(Yahan apna Instagram profile URL daalein)

---

✨ Features

· Direct public URL – without any advertisement / warning pages
· Coloured terminal output for better readability
· Port validation – only accepts valid port numbers (1–65535)
· Auto-detection of ssh command; warns if missing
· Cross-platform: works on Termux (Android), Linux, macOS, Windows

---

📦 Requirements

· Python 3
· openssh (SSH client) – pre-installed on most systems; if not:
  ```bash
  # Termux
  pkg install openssh
  # Debian/Ubuntu
  sudo apt install openssh-client
  ```

---

🚀 Installation & Usage

1. Download/Clone the repository
   ```bash
   git clone <repo-url>
   cd <repo-folder>
   ```
   Ya seedha script file save karein (example: portpub.py).
2. Run the script
   ```bash
   python portpub.py
   ```
3. Local Port enter karein
   ```
   👉 Apna Local Port Type Karein (Jaise: 8080): 3000
   ```
4. Public Link copy karein
      Terminal me kuch seconds baad aapko link milegi jaise:
      https://xxxxx.lhr.life
5. Band karne ke liye – Ctrl + C dabayein.

---

📂 Open / View MD File

Agar aapne yeh README.md file kisi code editor (VS Code, Termux text editor) me open karni hai:

· On Termux / Linux:
  ```bash
  nano README.md
  ```
  ya
  ```bash
  cat README.md
  ```
· On Windows:
    Right-click karein → Open with → Notepad / VS Code
    Ya browser me drag-and-drop karein (jaise Chrome markdown ko partially render kar leta hai).
· GitHub ya Git repository me
    Agar aapne repo push kiya hai, to GitHub automatically is file ko formatted show karega.

---

🛠️ How It Works

The script uses a reverse SSH tunnel with localhost.run:

```
ssh -R 80:localhost:<your_port> nokey@localhost.run
```

· -R 80:localhost:PORT maps remote port 80 to your local port.
· nokey@localhost.run creates a public subdomain without authentication.
· -o StrictHostKeyChecking=no skips host key prompt.

---

🙏 Thanks / Credits

· localhost.run for providing free SSH tunneling
· Termux community
· Aap – jo is tool ka use kar rahe hain ❤️

---

Agar aap chahein to is README.md file ko apne repo me daal kar YouTube videos ke description me ya Instagram bio/link ke saath share kar sakte ho.

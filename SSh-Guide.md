

### **SSH چیست؟**

**SSH (Secure Shell)** یه پروتکل امن برای اتصال به یه سیستم دیگه از راه دوره. مثلاً می‌خوای به یه سرور لینوکسی وصل بشی و بدون نیاز به مانیتور و کیبورد، اون رو مدیریت کنی؟ SSH این کارو برات انجام می‌ده، اونم به aصورت رمزگذاری‌شده.

---

## **۱. بررسی نصب SSH**

روی بیشتر توزیع‌های لینوکسی، بسته‌ی **OpenSSH** از قبل نصب شده. ولی اگه نصب نیست، این دستور رو اجرا کن:

🔹 **روی Ubuntu / Debian:**

```bash
sudo apt update && sudo apt install openssh-server -y

```

🔹 **روی CentOS / RHEL:**

```bash
sudo yum install -y openssh-server

```

🔹 **روی Arch Linux:**

```bash
sudo pacman -S openssh

```

بعد از نصب، سرویس SSH رو استارت کن و مطمئن شو که فعال باشه:

```bash
sudo systemctl enable --now ssh

```

وضعیت سرویس رو بررسی کن:

```bash
sudo systemctl status ssh

```

---

## **۲. اتصال به یک سرور از طریق SSH**

برای اتصال به یه سرور لینوکسی از طریق SSH، این دستور رو بزن:

```bash
ssh user@server-ip

```

مثلاً اگه یوزرنیمت **root** باشه و آی‌پی سرور **192.168.1.100**، این‌جوری وصل می‌شی:

```bash
ssh root@192.168.1.100

```

ازت پسورد می‌پرسه، واردش کن و وارد سرور می‌شی. 🎉

---

## **۳. تغییر پورت SSH برای امنیت بیشتر**

پورت پیش‌فرض SSH **۲۲** هست که برای امنیت بیشتر می‌تونی تغییرش بدی. برای این کار فایل تنظیمات رو ویرایش کن:

```bash
sudo nano /etc/ssh/sshd_config

```

خط زیر رو پیدا کن و یه عدد جدید به جای ۲۲ بذار، مثلاً 2222:

```bash
Port 2222

```

بعد SSH رو ری‌استارت کن:

```bash
sudo systemctl restart ssh

```

حالا برای اتصال باید پورت جدید رو مشخص کنی:

```bash
ssh -p 2222 user@server-ip

```

---

## **۴. اتصال بدون نیاز به پسورد با SSH Key**

برای اینکه هر بار پسورد وارد نکنی، می‌تونی یه **کلید SSH** بسازی:

```bash
ssh-keygen -t rsa

```

کلید ساخته شده رو به سرور بفرست:

```bash
ssh-copy-id user@server-ip

```

حالا بدون نیاز به پسورد وارد شو! 😎

---

## **۵. جلوگیری از حملات با Fail2Ban**

برای اینکه کسی نتونه با حملات Brute Force پسوردت رو حدس بزنه، **Fail2Ban** رو نصب کن:

🔹 **Ubuntu/Debian:**

```bash
sudo apt install fail2ban -y

```

🔹 **CentOS/RHEL:**

```bash
sudo yum install fail2ban -y

```

بعد این فایل رو بساز:

```bash
sudo nano /etc/fail2ban/jail.local

```

و این تنظیمات رو اضافه کن:

```
[sshd]
enabled = true
bantime = 1h
maxretry = 3
findtime = 10m

```

سرویس رو فعال کن:

```bash
sudo systemctl enable --now fail2ban

```

حالا هر کسی چند بار پسورد اشتباه بزنه، آی‌پی‌ش بن می‌شه!

---

## **۶. بستن دسترسی Root به SSH (برای امنیت بیشتر)**

تو فایل تنظیمات SSH این خط رو پیدا کن:

```bash
PermitRootLogin yes

```

و تغییرش بده به:

```bash
PermitRootLogin no

```

بعد ری‌استارت کن:

```bash
sudo systemctl restart ssh

```

---
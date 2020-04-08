### What is Spoof?
Spoof is a module dedicated to email spoofing. This can be deployed in many scenarios throughout Red Team assessments, penetration testing or any other security auditing scenarios. It is easily deployable and very reliable, only requiring access to a mail server.
### Methods
*This will explain the usage of the methods. If you don't need this, skip to the HowTo section.*

**spoof.Email()**<br>
`This initializes the module, setting up the smtplib instance. Only fails if you can't access internet.`<br>
**spoof.Email().login(**username, password**)**<br>
`Logs into the remote SMTP server using authorized credentials. Returns 0 if successful, 1 if failed.`<br>
**spoof.Email().setHeader(**spoofName, spoofFrom, spoofTo, subject**)**<br>
`Sets the email header using the supplied credentials. Returns 0 ALWAYS.`<br>
**spoof.Email().send(**message**)**<br>
`Sends the user supplied message to the target. Returns 0 if successful, 1 if failed.`
### HowTo: Module
To use it as a module is quite simple.
*In my scenario, I will be starting from the beginnning. This way the structure is completely understood.*

First, you will need to make your project directory.
```bash
cd ~
mkdir my-python-project
```

Next, we will need to clone the repository.
```bash
cd ~
git clone https://github.com/0xShaolin/EWAT
```

After that, we will need to copy the python script to our project workspace.
```bash
cp EWAT/Modules/spoof.py my-python-project
```

Then we will change into our project directory and begin programming with your favorite text editor or IDE.
```bash
cd my-python-project
nano main.py
```

To begin, we will need to import 2 modules within our project. SMTPLib is part of Python's standard library while spoof was imported.
```python
import smtplib, spoof
```

We will then initialize the class that handles the spoofing.
```python
x = spoof.Email()
```

Next, you will need to login to the SMTP server. Use your email address as the first parameter and your password as the second.
```python
x.login("test@cock.li", "p4$$w0rd")
```
It should be noted that this method returns 0 for success and 1 for unsuccessful logins.

After this, you can either take user input or hardcode the values for the Email header.
```python
x.setHeader("John Doe", "attacker@example.com", "target@example.com", "Subject")
```

Finally, you either take the user supplied message or hardcode your own, and send the message.
```python
x.send("I am testing your staff for their phishing awareness. Hope it works!")
```

If you would like to exit cleanly, you can call the close method as follows:
```python
x.close()
```
### HowTo: Standalone
This way is much faster and easier to deploy, but it limits the capability by providing nothing more than base functionality. If you would like to customize it(such as with a gui, colored prompts, etc) it would be wiser to use it as a module.

First, we need to clone the repository.
```bash
cd ~
git clone https://github.com/0xShaolin/EWAT
```

Then, we change into the Modules directory.
```
cd EWAT/Modules
```

Lastly, we execute the program and supply the required input.
```python
python spoof.py
```
---
Thanks for reading and I hope you use this module to enhance your skills and achieve results! I, the creator, am not responsible for any crimes committed using my scripts and it's fair and legal use is the responsibility of the end user.
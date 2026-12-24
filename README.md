# THIS PROJECT HAS BEEN DISCONTINUED. Adjustments were last made on the file update day.

## About this copy

This is a fork kept for history. Alucard was created by fweak1337 and the contributors to [Alucard-Selfbot/Alucard-Selfbot-src](https://github.com/Alucard-Selfbot/Alucard-Selfbot-src). I did not create it.

My changes were small: in October 2020 I replaced the console banner in `Main.py`, and in February 2025 I edited this README. The features are the work of the original authors.

The project is discontinued. Automating a personal account is against Discord's terms, so please do not run it.

# Setup
  - Since it's discontinuted and some good guy (trickstr) decided to make a video tutorial about it
  - There are the steps: https://www.youtube.com/watch?v=Sqwdlvr5xvo

# Legality

Everything you can see here has been made for educational purposes and proof of concepts. I do not promote the usage of my tools, I do not take responsability on the bad usage of this tool.

README edited by Trishanth in 2025. Original text by the Alucard project members.





[![Run on Repl.it](https://repl.it/badge/github/Alucard-Selfbot/Alucard-Selfbot-src)](https://repl.it/github/Alucard-Selfbot/Alucard-Selfbot-src)

##### thanks for the yt vid ~ Fweak

# Q&A
- Q: **`SSL Certificate Error`**
- A: Just install [CRT File](https://crt.sh/?id=2835394). Then run it and install. (This is common and it was a certificate that expired May 30th 2020. But a new one came out so install it.). If you wanna go into further detail then head to [SITE](https://support.sectigo.com/Com_KnowledgeDetailPage?Id=kA03l00000117LT).  
- Q: **`Module Missing`**
- A: Just run `pip install -r requirements.txt` in console. This insures that all modules required for Alucard are installed and up to date!
- Q: **`Windll not found`**
- A: Alucard uses some windows features from modules. Example windll from ctypes. windll is used to add the console title. You can remove the title setters in-order to fix it.
- Q: **`TypeError: __new__() got an unexpected keyword argument 'deny_new'`**
- A: This error occured on an old installation of discord.py to fix simply run :`pip install -U discord.py` this updates discord.py!

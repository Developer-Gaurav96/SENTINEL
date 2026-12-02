Sentinel

This application provides a multi platform ‘dashboard’ for monitoring system resources.

It can display various system related data for example, CPU, memory, disk and network information.

Wow! 👇

![Sentinel Dashboard](assets/SENTINEL.png)

HOW IT WAS CREATED :D

The application was created in:

- [Python](https://www.python.org/)

- [psutil](https://psutil.readthedocs.io/)

- [py-cpuinfo](https://github.com/workhorsy/py-cpuinfo)

- [Rich](https://rich.readthedocs.io/)

HOW TO USE IT :D

Python 3 and pip must be installed on your computer.

1) Download the source code onto your device.

```sh

git clone https://github.com/Developer-Gaurav96/SENTINEL.git

cd SENTINEL

```

2) Set up a virtual environment.

```sh

python -m venv .venv

```

3) Switch on your virtual environment.

For Linux and macOS:

```sh

source .venv/bin/activate

```

For Windows:

```powershell

.venv\Scripts\activate

```

4) Install the relevant libraries.

```sh

pip install -r requirements.txt

```

5) Use Sentinel

```sh

python main.py

```

Hit `Ctrl+C` to end the dashboard.

WHAT I LEARNED

Whilst developing my Sentinel application I learnt how to retrieve and show live system data on a terminal screen using Python.

I learnt how to utilise various libraries including psutil and py-cpuinfo, to obtain information regarding the computers CPU, memory, disks and processes.

Furthermore, I learnt how to implement the Rich library in order to design an effective and easy to view terminal interface with features such as tables, panels and colour. It also enabled me to provide live updated information.

Structuring the interface together and ensuring the network and processes data continually and accurately refreshed and displayed was particularly difficult.

Throughout this process my knowledge of functions, dictionaries and error handling was developed further. In addition, I continued to learn about additional external Python libraries.

I also recognised that, in order to successfully construct a project, alongside coding it is essential to test and then analyse and amend any problems that may occur.

AI DISCLOSURE

During the creation of my project I referred to ChatGPT in order to firstly gain fundamental knowledge, secondly to troubleshoot and thirdly to assess and alter my code. I also used it in order to investigate methods of further enhancing my project.

It was of great assistance in helping me to comprehend how various sections of my project interacted with each other and also supported me when I encountered difficulties.

Although I used AI to support my learning and troubleshooting, I still manually produced and altered my project code. Thus I did not fully depend on AI to construct my project.

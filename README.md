# steady-progress
this is my documented progression

Sites favoritados: 

https://www.hackthebox.com/individuals/beginners

https://www.wireshark.org/

https://tryhackme.com/

https://overthewire.org/wargames/bandit/

https://manpages.ubuntu.com/manpages/noble/man1/intro.1.html

https://labex.io/linuxjourney

https://github.com/Ahoooy/steady-progress

Sugestão do que aprender em ordem:

1 Redes e Linux (mais ou menos em paralelo)

2 Python e Bash, começando cedo mas sem esperar dominar

3 Fundamentos de segurança

4 Prática em plataformas como TryHackMe (trilhas para iniciantes, como "Pre Security" e "Cyber Defense" ou "Jr Penetration Tester"), que deixam você experimentar ataque e defesa e descobrir do que gosta

5 Certificação opcional: CompTIA Network+ e Security+ são boas referências de conteúdo, mesmo que você não faça a prova

Cursos mais alinhados com segurança:

1 Tecnólogo em Segurança da Informação (2 a 2,5 anos): é o mais focado. Cobre redes, sistemas, criptografia, governança e normas. Bom para entrar rápido no mercado.

2 Tecnólogo em Redes de Computadores: forte em redes e infraestrutura, que é o alicerce de tudo. Muita gente de segurança vem daqui.

Como escolher, considerando que você ainda não definiu a trilha

Se quer uma base ampla e flexível: Ciência da Computação ou Sistemas de Informação.

Se quer entrar no mercado mais rápido: Tecnólogo em Segurança da Informação ou Redes.

Em qualquer caso, a faculdade sozinha não basta. O que realmente faz diferença na contratação é a prática (laboratórios, CTFs, projetos) e certificações, então vale combinar os dois.

Mês 1: fundamentos práticos

Linux: instale uma VM (VirtualBox) com Ubuntu ou Kali e use todo dia (OK). Aprenda navegação, permissões, grep, ssh, gerenciamento de pacotes. Plataformas gratuitas como o OverTheWire (Bandit) ensinam isso de forma jogada.

Redes: comece pela trilha Pre Security do TryHackMe, que cobre redes, web e Linux do zero. Complemente com vídeos de redes (o curso gratuito de Redes do Gustavo Guanabara não existe, mas há bons canais em português como o do Professor Gabriel Pato e o Curso em Vídeo para lógica; vale pesquisar "redes para iniciantes" e escolher uma playlist bem avaliada).

Lógica de programação: comece Python com um curso gratuito (o Curso em Vídeo de Python, do Gustavo Guanabara, é um clássico em português).

Mês 2: aprofundar e experimentar

Python: continue e faça pequenos scripts (ler um arquivo de log, contar acessos por IP, consultar uma API).

Wireshark: capture seu próprio tráfego e identifique DNS, HTTP, handshake TCP.

TryHackMe: faça trilhas introdutórias como Cyber Defense ou Jr Penetration Tester (ou módulos de cada) para sentir qual lado atrai mais.

Conceitos de segurança: leia sobre a tríade CIA, criptografia básica e OWASP Top 10.

Ao longo dos dois meses

Estude de 5 a 8 horas por semana, de forma constante, em vez de maratonas.

Anote o que aprende (um caderno ou repositório no GitHub). Isso vira portfólio com o tempo.

Se quiser um monte de contexto: acompanhe podcasts e canais de segurança em português para se familiarizar com o vocabulário.

Literatura:

The Linux Command Line (William Shotts): excelente para quem está começando no terminal. A versão em inglês é gratuita no site do autor.
Automate the Boring Stuff with Python (Al Sweigart): ensina Python resolvendo problemas práticos. Também é gratuito online, e há tradução em português publicada pela Novatec.
Practical Packet Analysis (Chris Sanders): ensina a usar o Wireshark de verdade, combinando bem com a parte de redes.

Redes (para ler aos poucos, junto com o curso)

Redes de Computadores (Andrew Tanenbaum): clássico, muito usado nas faculdades brasileiras, mas denso.
Redes de Computadores e a Internet (Kurose e Ross): costuma ser considerado mais didático que o Tanenbaum. Se for ler só um, eu começaria por ele.

Segurança, visão geral

Criptografia e Segurança de Redes (William Stallings): também comum em grades de cursos de segurança. Vale como referência durante o tecnólogo.
Linux Basics for Hackers (OccupyTheWeb): bom para ligar Linux com segurança de forma prática.

Quando já estiver mais confortável (ofensiva)

Penetration Testing: A Hands-On Introduction to Hacking (Georgia Weidman): vai montando um laboratório e fazendo testes passo a passo.
Hacking: The Art of Exploitation (Jon Erickson): mais técnico, exige base em programação e C.
The Web Application Hacker's Handbook (Stuttard e Pinto): referência clássica de segurança web. É antigo, então use como base conceitual.

Leituras mais leves, para motivação e cultura da área

The Cuckoo's Egg (Cliff Stoll): a história real de um administrador que rastreia um invasor nos anos 80. Lê-se como romance.
Ghost in the Wires (Kevin Mitnick): memórias de um dos hackers mais famosos. Divertido, mas não é livro técnico.

Sugestão prática para os próximos 2 meses: Shotts (Linux), Sweigart (Python) e, se sobrar fôlego, Sanders (Wireshark). Deixe os outros para depois, quando você conhecer a grade do curso e souber qual lado te atrai mais.

----------------------------------------------------------------------------------------------------------------------------------------------------------------
12/03/2026 Criando uma base solida aprendendo a origem do Linux e comandos basicos ~approx 2h boas de estudo
maybe revisit https://labex.io/linuxjourney/courses/getting-started 

Learned how Linux was created and improved

Linux is a kernel, the core piece of software that manages hardware, memory, processes, and lets other programs talk to the machine.

Learned different distros (software built around the Linux kernel) their package managements and files, their applications for different users

Distros like Debian and Red Hat are stable foundations used for long-term reliable use but may not be beginner user friendly

Ubuntu is based on debian, using the same packaged software and repository management (apt and .deb) and can be easier to use 

Red Hat is focused on enterprise use and is the base for Fedora (dnf and .rpm) but Fedora is frequently used by testers because it receives frequent updates that can break the system while it gives more freedom

Debian is open source and globally maintained while Red Hat is a company, fedora is user maintained

Linux Mint too is Debian based but its focus is desktop experience

Gentoo is one of the most customizable and because of that beginners will have difficulties

Arch Linux receives constant releases rather than scheduled 

Next step: complete https://labex.io/linuxjourney/courses/command-line

12/05/2026 https://labex.io/linuxjourney/courses/command-line

The shell:

The shell is what runs behind the terminal window, it  interprets and executes the commands and print them back to you

When opened the terminal window will show the shell prompt, its appearance can vary, but it often shows your username, host name, and current directory.

example

cooke@ubuntu:/home/cooke $

$ means ready for commands as a normal user

# means ready for admin tier commands

Commands often follow: command options arguments


pwd (Print Working Directory)

The entire filesystem starts from a single top-level directory called the root directory, represented by a forward slash (/). From the root, the directory tree branches into subdirectories, which can contain files and more subdirectories.

Here is a simplified example of what this structure looks like:

/
|-- bin
|   |-- file1
|   |-- file2
|-- etc
|   |-- file3
|   `-- directory1
|       |-- file4
|       `-- file5
|-- home
|-- var


Use pwd when:

You are following instructions and need to confirm your location.

A command failed because a file path was wrong.

You moved through several directories and lost track of where you are.

You want to copy the current directory path into another command.

cd (Change Directory)

The destination must be a directory rather than a regular file. If the directory does not exist, its name is typed incorrectly, or you lack permission to enter it, cd reports an error instead of changing location.

Essential Navigation Shortcuts
Navigating with full paths can be tedious. Fortunately, the shell provides several shortcuts to make moving around much faster.

.. (parent directory): Moves you one level up to the directory containing your current one.
~ (home directory): A shortcut to your personal home directory, like /home/pete.
- (previous directory): Takes you back to the last directory you were in.
You can use these shortcuts with cd:

$ cd ..
$ cd ~
$ cd -

Running cd with no directory argument also takes you to your home directory.

ls (List Directories)

The ls command lists files and directories so you can inspect your current location or another path.

By default, the ls command will list the directories and files in your current directory. However, you can also specify a path to list the contents of a different directory.

Viewing Hidden Files
Not all files in a directory are visible by default. In Linux, filenames that start with a dot (.) are hidden. You can view them with the -a option, which stands for all.

$ ls -a
.  ..  .bashrc  Documents  Pictures

Getting Detailed Information
Another essential ls option is -l for long format. It shows file permissions, number of links, owner, group, size, modification time, and name.

$ ls -l
Here is an example of the output:

pete@icebox:~$ ls -l
total 80
drwxr-x--- 7 pete penguingroup   4096 Nov 20 16:37 Desktop
drwxr-x--- 2 pete penguingroup   4096 Oct 19 10:46  Documents
drwxr-x--- 4 pete penguingroup   4096 Nov 20 09:30 Downloads
drwxr-x--- 2 pete penguingroup   4096 Oct  7 13:13   Music
drwxr-x--- 2 pete penguingroup   4096 Sep 21 14:02 Pictures
drwxr-x--- 2 pete penguingroup   4096 Jul 27 12:41   Public
drwxr-x--- 2 pete penguingroup   4096 Jul 27 12:41   Templates
drwxr-x--- 2 pete penguingroup   4096 Jul 27 12:41   Videos

For easier file sizes, add -h for human-readable output:

$ ls -lh

Sometimes you may want to change the sort order. The -r option lists files and directories in reverse order.

$ ls -r

You can sort by modification time with -t, then reverse it with -r:

$ ls -lt
$ ls -ltr

Useful combinations include:

$ ls -lh
$ ls -la
$ ls -ltr

Common ls Options
-a: Show all files, including hidden files.
-l: Use long format.
-h: Show human-readable sizes with -l.
-r: Reverse the sort order.
-t: Sort by modification time.
-S: Sort by file size.
-d: List the directory itself instead of its contents.

Next Step: https://labex.io/lesson/touch-command?learn=true

The touch command changes file timestamps. It is also commonly used to create one or more empty files.

If the named file does not exist, touch creates it as an empty file:

$ touch mysuperduperfile
You can create several files in one command by listing each name:

$ touch file1.txt file2.txt file3.log

Next Step: https://labex.io/lesson/file-command?learn=true

--------------------------------------------------------------------------------------------------------------------

Mudança de rota, apos conversa com Rick decidi focar nos conceitos basicos que vou usar no dia a dia

Linux e linguagens serao complementos

O foco agora sera em redes e conceitos basico de hacking ofensivo

https://app.hackingclub.com/training/learning-paths/2/lesson/242

Aula sobre IP/TCP

IP = Endereço unico, dentro de uma rede domestica existe o ip principal e os ips unicos dos aparelhos conectados

DNS = Nome que representa um endereço IP, por exemplo google.com representa o ip 8.8.8.8

TCP = Processo de basico de conexão entre IPs (SYN>SYN ACK>ACK) e a conexão é então estabelecida

O Professor utiliza o terminal para simular uma conexao em loopback primeiro

E depois conecta com o google e demonstra atraves do wireshark todo o processo TCP

Inclusive uma mensagem enviado no loopback (oi) aparece em hexadecimal e ao traduzir na tabela ascii descobrimos a mensagem

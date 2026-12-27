# TP_Telnet_RPC

## telnet.x
<img width="324" height="119" alt="image" src="https://github.com/user-attachments/assets/51bb697b-fed5-4b62-827b-04a5b85a8142" />

> j'ai cree une fichier XDR telnet.x avec une nom de program TELNET_PROG et version TELNET_VER qui contient une fonction string command(string) qui retourne une char* et une argument char*

## telnet_server.c
<img width="732" height="710" alt="image" src="https://github.com/user-attachments/assets/f4c18152-81a4-4e58-8ea1-4e58af5f4376" />

> telnet_server.c le code de cote serveur qui contient la fonctoin command_1_svc qui recoit une chaine de charachtere(c'est le command) et depuis quant(le client),

> premierement j'ai declare une chaine de charachter static buffer_out a de taille [1024] qui contient la resultat d'execution de command

> une chaine de charachtere buffer_in (j'utiliser dans la boucle a cote de lire les resultat de l'execution de command on des chunks

> le resultat copy le contenu de buffer_out

> une chaine de charachtere qui copier le contenue de argp argument depuis le client j'utilise les fontion strspn et strcspn pour tapez la command sans les espaces ou les saute de lign

> une condition quit confirme que la variable cmd contient le mot "cd" si oui changer le repertoire

> enfin ouvrir une pipe utilisant la command popen

## telnet_client.c

<img width="699" height="914" alt="image" src="https://github.com/user-attachments/assets/c3d19bbd-89aa-4bd6-ad27-5440848ca944" />

>Ici ona le morceau de code client qui gerer la cote client, Il donnet le terminale a l'utilisateur et boucle jusqu'a l'utilisateur tappez la command exit sinon il continue est afficher la resultat de command taper

## Test d'application

<img width="524" height="164" alt="image" src="https://github.com/user-attachments/assets/3c4be464-0a3c-421f-8129-007ef8c04c2a" />

<img width="479" height="198" alt="image" src="https://github.com/user-attachments/assets/2ad70483-b76e-4d2c-a275-c141bd45b10d" />




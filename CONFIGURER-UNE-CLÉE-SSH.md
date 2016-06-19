CONFIGURER UNE CLEE SSH.

 D'abord veuillez vous rendre dans votre répertoire personnnel, puis insérer les codes suivant:
###  `$ cd`
puis
### `$ ssh-keygen -t dsa`
Generating public/private dsa key pair.
Enter file in which to save the key
###  `(/home/mlx/.ssh/id_dsa)` 

Enter passphrase (empty for no passphrase):
###veuillez creér une phrase mot de passe (attention veillez à la conserver pour vous en rappeller!)

Enter same passphrase again:
###(vous devez l'écrire de nouveau pour confirmer celle-ci)

Your identification has been saved in /home/mlx/.ssh/id_dsa.
Your public key has been saved in /home/mlx/.ssh/id_dsa.pub.
la clée ssh est crée:
vous devriez voir ceci sur votre écran:
###The key fingerprint is:
5c:d9:d8:c5:3d:8d:0b:10:33:42:9c:83:45:a1:d0:61 mlx@neptune.foo.org


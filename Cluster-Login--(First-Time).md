Welcome to the CICA cluster!

To connect to the cluster for the first time: 

1. Fill in [this google form](https://docs.google.com/forms/d/e/1FAIpQLSftOAzYRIMTksfE6OsbPgVVi8Qklu287-pbDIjJYyVb1KEFog/viewform?usp=sf_link) to request an account, and send and email to `cica_admin@phys.nthu.edu.tw` to let us know that you have filled it in. We will then send you a temporary password. 

_Please tell us what username you prefer. You are free to choose. 4-8 latin characters is standard. If you have no preference, we suggest your initials followed by your surname (e.g. `apcooper`, `kcpan`). We suggest something fast to type (you will have to type it a lot) and sensible (it will be visible to everyone). You may want to choose the same username that you use regularly on another system._

2. In a terminal on your local machine, run `ssh your_account_name@fomalhaut.astr.nthu.edu.tw`

You should see this screen:
```
  ______                    _ _                 _
  |  ___|                  | | |               | |
  | |_ ___  _ __ ___   __ _| | |__   __ _ _   _| |_
  |  _/ _ \| '_ ` _ \ / _` | | '_ \ / _` | | | | __|
  | || (_) | | | | | | (_| | | | | | (_| | |_| | |_
  \_| \___/|_| |_| |_|\__,_|_|_| |_|\__,_|\__,_|\__|

      ------------------------------------------

         Institute of Astronomy, NTHU, Taiwan

    -------------------------------------------------
    Unauthorized access to this machine is prohibited
    Press <Ctrl-D> if you are not an authorized user
    -------------------------------------------------
```
3. Type your temporary password now
4. Follow the instructions to set a new password, following the guidelines below. If you are not automatically asked for a new password, please use the command `yppasswd` to change it.
5. Enjoy coding! You can follow [[this guide|Cluster-Login]] for more tips on logging in to the cluster quickly and securely. 


#### Password Guidelines

> [!IMPORTANT]
> We now enforce a strict password complexity policy. These guidelines are not optional.

* Minimum 8 characters
* Including at least one digit, lowercase letter, uppercase letter, and symbol (!@#$ etc.)
* Not containing your username
* Not containing common English dictionary words
* Not containing more than 3 of the same character in a row (111 etc.)
* If you are changing your password, you cannot re-use your last 3 passwords.

> [!TIP]
> To protect against brute-force password attacks, your IP address will be temporarily banned if you type the wrong password 5 times in a short period when connecting with `ssh`. This ban will last for about 15 minutes, so just wait, then try again. If your IP address is banned *twice* on the same day, the second ban will last much longer. If this happens, contact an administrator.


Linux Commands
1. sudo apt update && sudo apt install terminator (this is for different command line in ubuntu)
2. cat .bash_history (to see history of commands you typed)
3. echo $HISTFILESIZE (2000 commands can be written/store)
4. history (history of commands can show 1000 commands)
5. echo $HISTSIZE (gives 1000 , which represents 1000 commands can be in history)
6. linux commands are case sensitive (small & capital letter can be treated differently)
7. history (gives list of commands then you can run any command based on number ! number see below image)

![image](https://user-images.githubusercontent.com/96523990/161815347-e35a02a3-24f4-456c-bba8-a1ba5fba3401.png)
 this is to run commands based on history command number
8. !! (for recent command)
9. !-2(from below commands list,it will execute 3rd command)
10. history -d 12 (deletes the command on line number 12)
11. history -c  (deletes all commands)
12. put a space infront of a command it won't store that command in history (it applies only for ubuntu )
13. echo $HISTCONTROL (command controls the characters of history)

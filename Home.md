Welcome to the Playbooks wiki!

# Ejecutar el playbook pasando parametros desde el CLI
ansible-playbook --extra-vars '{"V_USR":"usuario", "V_PASS":"pass", "V_SERVER":"server"}' play_Histo.isban.yml

#O desde script bash:

> #!/bin/bash


> func_playHisto(){
> echo
> echo "Ejecutando playbook "
> echo
> ansible-playbook --extra-vars '{"V_USR":"user",
>                                 "V_PASS":"XXXXXXXX",
>                                 "V_SERVER":"server" ,
>                                 "V_F":"file.zip"}' --tags "ejecutame,playme"  
> }

> #Main
> func_playHisto play_Histo.yml

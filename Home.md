Welcome to the Playbooks wiki!

# Ejecutar el playbook pasando parametros desde el CLI
ansible-playbook --extra-vars '{"V_USR":"usuario", "V_PASS":"pass", "V_SERVER":"server"}' play_Histo.isban.yml
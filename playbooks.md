# playbooks

## command in playbook

---
- hosts: all
  tasks:
    - **command**: hostname

est l'équivalent de la commande adhoc

`ansible -m commande -a "hostname all`

## module apt

### exemple loadbalancer
     
---
- hosts: loadbalancer
  tasks: 
    - name: install ngnix
      **apt**: name=ngnix state=present update_cache=yes
      

_{{update_cache}} permet de 


### exemple database mysql

--- 
- hosts: database
  tasks:
    - name: install mysql
      **apt**: name=mysql-server state=present update_cache=yes


## become 

installer par ngnix demande une escalation

---
- hosts: loadbalancer
  **become**: true
  tasks: 
    - name: install ngnix
      apt: name=ngnix state=present update_cache=yes

_ cela fait qu'on execute le playbook en faisant sudo avant_    


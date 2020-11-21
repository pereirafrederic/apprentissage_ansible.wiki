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

## with_items

---
- hosts: webserver
  become: true
  tasks: 
    - name: intall apache2
      apt: name=apache2 state=present update_cache=true

    - name: intall apache3
      apt: name=apache3 state=present update_cache=true


devient en utlisant jinja et with_items

---
- hosts: webserver
  become: true
  tasks: 
    - name: intall all components
      apt: name=**{{item}}** state=present update_cache=true
      **with_items**:
        - apache2
        - apache3

_jina utilise {{}} pour utiliser des variables_


## service



---
- hosts: loadbalancer
  tasks: 
    - name: install ngnix
      apt: name=ngnix state=present update_cache=yes

    - name: ensure ngnix is started
      **service**: name=ngnix state=started enabled=yes

_service est un module_
_state d'un service (started, stop, restarted)_
_enable TOOD_

parfois le name apt ne correspond pas au name du service (appelé sequel en anglais)
par exemple
* apt = mysql-server  
* service = mysql
  


## apache module

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      **apache_module**: state=present name=wsgi

 là il faudrait refaire un restart de apache2 pour prendre en compte l'action apache_module
on utilise alors handlers  et notify

## handlers -  notify

---
- hosts: webserver
  become: true
  tasks:
    - name: install web components
      apt: name={{item}} state=present update_cache=yes
      with_items:
        - apache2
        - libapache2-mod-wsgi
        - python-pip
        - python-virtualenv
 
    - name: ensure apache2 started
      service: name=apache2 state=started enabled=yes

    - name: ensure mod_wsgi enabled
      apache_module: state=present name=wsgi
      **notify**: restart apache2

  **handlers**:
    - name: restart apache2
      service: name=apache2 state=restarted
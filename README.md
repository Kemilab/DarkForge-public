# DarkForge-Infra

## Repo strucutre

## Hosts config

All server are located in `./inventory/hosts.yml`

Each server is setup as a child object. This allows from finer varible and custom configuration setup

---

## Hosts variables

Group vars and per host var are located in `./inventory/group_vars/*`

- /all - common vars that are not host depended
- /vault - ansible vault storage
- /compute,management,vpn,... - host specific variables

---

## Playbooks

Playbooks should follow the ansible lint style guide and general best practises from ansible community.

General rule of thumb is:

- keep play CI/DC ready. No vars promt from aplication specific playboks and change only what needs to be changed
- if a playbook restart services or a whole host make sure to note that on the top of the playbook in form of a comment
- every playbook must start with commnets about what that playbook does, any destructive action it does (deleting a bunch of files, modifiying files with sed, ect). This should be redable in no more than 10s

You may not declare service roles per host that are already defined in  `./playbooks/site.yml` **Basline every node**.
This prevents plays from running twice.

  ### Playbook informatin template


  ```
    # This playbook does what
    # This playbook uses wich roles
    # If this playbook uses hosts specific vars, list the most important ones
    # Tasks/plays that are run after, or specific ways to run a playbook
  ```

### Roles

Roles are used when there is more than 4 tasks in a playbook or when a new service is being installed.


Roles are made with a `./playbooks/create_role.yml` playbook. It will create a new directry in `./roles` folder and than create templates, main.yml, tasks files and folders. The play comes with some variables that are filled with a user promt inside the terminal.

## Exepctions
Arcane for now does not support single token for deployment of new servers. Rather it's needed to firs create new enviroment in arcane ui and paste the token with the coresponding server hostname in Ansible vault

Nextcloi AIO is a single container that runs whole nextcloud stack rather that it being provisioned as multiple containers.

### Interesting notes

Guard against the whole class of it going forward: the key: "{{ var }}" mapping form instead of the - KEY=value list form is less prone to this, since YAML trims around the colon:

yaml
environment:
AGENT_TOKEN:{{ vault_arcane_tokens[inventory_hostname] }}

docker inspect backrest | jq '.[0].NetworkSettings.Ports'
docker inspect backrest | jq -r '.[0].Config.Env[]'
ansible-inventory --host htz-pro-comp-01 | jq 'keys'

ansible all -a "date" 

security delete-generic-password -a ansible -s ansible-vault
security dump-keychain | grep ansible
security delete-generic-password -a ansible -s ansible-vault -U #to update the password

ansible localhost -m debug -a 'var=ansible_vault_secret_name'


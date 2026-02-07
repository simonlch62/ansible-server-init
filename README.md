# Ansible Server Init - Preparation des serveurs

Provisionnement automatique de l'utilisateur `deploy` avec cle SSH et droits sudo sur les machines cibles.

Ce playbook doit etre execute **avant** le deploiement du cluster Vault HA.

## 1. Structure du projet

```
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── all/
│       ├── vars.yml
│       └── vault.yml          # chiffre avec ansible-vault
├── playbooks/
│   └── server-init.yml
└── roles/
    └── server-init/
        ├── defaults/main.yml
        └── tasks/main.yml
```

## 2. Ce que fait le playbook

1. Cree l'utilisateur `deploy` avec mot de passe
2. Configure sudo sans mot de passe
3. Deploie la cle publique SSH
4. Verifie que la connexion SSH par cle fonctionne

## 3. Mise en place

### 3.1 Pre-requis

- Ansible + collection `ansible.posix` :
  ```bash
  sudo apt install ansible sshpass    # Debian
  sudo dnf install ansible-core sshpass  # RHEL
  ansible-galaxy collection install ansible.posix
  ```

### 3.2 Configurer les secrets

Editer le fichier vault avec les vrais mots de passe :

```bash
ansible-vault edit group_vars/all/vault.yml
```

Contenu a renseigner :

```yaml
vault_root_password: "mot_de_passe_root_des_serveurs"
deploy_password: "test"
```

### 3.3 Chiffrer le fichier vault (premiere fois)

```bash
ansible-vault encrypt group_vars/all/vault.yml
```

Ansible demandera un mot de passe pour le chiffrement.

### 3.4 Lancer l'initialisation

```bash
ansible-playbook playbooks/server-init.yml --ask-vault-pass --diff
```

### 3.5 Verifier

```bash
ssh -i ~/.ssh/id_ed25519 deploy@192.168.92.141 whoami
```

Doit retourner `deploy` sans demander de mot de passe.

## 4. Enchainement avec le projet Vault HA

Une fois l'initialisation terminee, lancer le deploiement Vault :

```bash
cd ../ansible-vault-ha-cluster
ansible-playbook playbooks/site.yml --diff
```

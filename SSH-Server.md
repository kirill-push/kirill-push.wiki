# Connections
## Create RSA key

`ssh-keygen -t rsa`

**Filename**: Choose file name (example: id_servername)<br>
**Password**: If you don't want to print password every time - then it should be empty

## Copy to server

`scp ~/.ssh/id_servername.pub kirillpush@servername:`

## On server

### If there is no `.ssh` folder or `authorized_keys` file:

`mkdir -p ~/.ssh`<br>
`touch ~/.ssh/authorized_keys`

### Copy key to file

`cat ~/id_servername.pub >> ~/.ssh/authorized_keys`<br>

From this moment file `id_servername.pub` is not needed for connection.

### Move key to .ssh folder or delete it
**Move**:`mv ~/id_servername.pub ~/.ssh/`<br>
**Delete**: `rm ~/id_servername.pub`


## On local machine
### Add rsa key path to local ssh config:

`IdentityFile ~/.ssh/id_servername`<br>
`IdentitiesOnly yes`


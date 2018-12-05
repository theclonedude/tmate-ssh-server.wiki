tmate-slave make编译失败
tmate-ssh-server.c: In function ‘prepare_ssh’:
tmate-ssh-server.c:349:29: error: ‘SSH_BIND_OPTIONS_IMPORT_KEY’ undeclared (first use in this functio
n)
  ssh_bind_options_set(bind, SSH_BIND_OPTIONS_IMPORT_KEY, rsakey);
                             ^
tmate-ssh-server.c:349:29: note: each undeclared identifier is reported only once for each function i
t appears in

# Serveurs — administrer par le compte de l'agent

**DÉCLENCHEUR** : je m'apprête à agir sur un serveur que l'on administre, par `ssh`, `scp`, `rsync` ou un outil qui passe par un alias ssh. Un hébergeur git (`git push`, `gh`) n'en est pas un.

**À LA PLACE de** prendre l'alias de l'opérateur, chercher dans `~/.ssh/config` un alias `<hôte>-agent` et passer par lui, lecture comprise. Pour le VPS, c'est `ssh vps-agent`, jamais `ssh vps`, qui reste réservé à l'opérateur. Si l'hôte n'a pas d'alias `-agent`, demander avant d'y agir, lecture comprise.

**Sur le VPS, le `sudo` d'`agent` est sans mot de passe.** Il ne dispense pas d'`intention.md` : un geste qui atteint la production, comme redémarrer un service ou toucher au pare-feu, se nomme avant.

**POURQUOI** : les clés des deux comptes sont chargées dans l'agent SSH, donc `ssh vps` passe sans rien refuser. Mes gestes se mêlent alors à ceux de l'opérateur dans les journaux du serveur, et ne se révoquent plus à part.

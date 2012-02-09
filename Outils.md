## Émulateur x86
Le développement se fait principalement à l'aide de **QEMU**, mais il est possible d'utiliser Bochs ou VirtualBox également.

## Compilateur
Actuellement, TacOS ne compile qu'avec **gcc**. Normalement gcc 4.3, 4.4, 4.5 et 4.6 doivent permettre de générer un binaire fonctionnel (à vérifier). Il est aussi possible de compiler avec clang mais actuellement le binaire généré ne veut pas booter (Ticket #28).

## Debuggage
Facultatif.
Il existe plusieurs solution pour debugger:

* **gdb** avec qemu (make runqemugdb): souvent la solution préférée pour sa simplicité d'utilisation.

* Debugger built-in de Bochs: plus anecdotique que gdb, mais étant built-in à l'émulateur, il peut accéder à des données auxquelles gdb n'a pas accès (certains registres du processeur notamment) 

## Documentation
Facultatif. Le code est documenté de telle sorte qu'il soit possible de générer de la documentation à l'aide de **Doxygen**. Pour avoir les graphiques, il est nécessaire d'installer **graphviz** également.
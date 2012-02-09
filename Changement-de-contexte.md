Le changement de contexte est un point critique dans le fonctionnement d'un système d'exploitation multitâche. Ce n'est pas une partie du code de TacOS qui va être amené à changer souvent, et au final il ne tiens que sur une centaine de lignes de code. Cela reste cependant une partie complexe qu'il peut être bon de comprendre.

## Qu'est-ce que le changement de contexte?

### Description

Le changement de contexte est un mecanisme clé dans l'execution et l'ordonnancement des tâches. Il permet d'une
part, à partir de l'état d'exécution d'un processus (c'est à dire des valeurs de ses registres), rétablir son execution,
tout en sauvegardant l'état d'exécution du processus courant. Il doit permettre également de changer le niveau de privileges. En effet, l'ordonnanceur étant exécuté avec les privilèges du noyau (ring 0), le changement de contexte doit permettre aussi de repasser en privilege utilisateur (ring 3) que de rester en mode kernel si le processus à rétablir a été arrêté pendant un appel système.

### Solutions possibles

* Solution Hardware proposée par Intel

(todo)

* Solution logicielle

(todo)


## Explication de l'instruction IRET

(TODO)

## Changement de contexte dans TacOS

(TODO)
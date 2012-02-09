Chaque processus contient une table des descripteurs de fichiers ouverts. En tout, un processus ne peut ouvrir que FOPEN_MAX fichiers. Chaque entrée de cette table contient 2 informations : si l'entrée est utilisée et l'adresse du descripteur de fichier ouvert (ofd).

Un descripteur de fichier ouvert contient toutes les informations utiles pour décrire un fichier, préciser l'octet actuel, l'inode, le cluster, etc. L'ofd est alloué et initialisé lors du open puis il sera passé en argument à chaque fonction du type read, write, seek, etc.

                              +-----------------+           
                              |     Process     |          
    +-----------+             |  +-----------+  |           +-----------+
    |Flags      |             |  |     |     |  |           |Flags      |
    |-----------|             |  |-----------|  |           |-----------|
    |read_ptr   |         ----|->|used | ofd |--|---        |buffer     |
    |-----------|  Indice |   |  |-----------|  |  |        |-----------|
    |buffer_base|   dans  |   |  |     |     |  |  |Adresse |           |
    |-----------| la table|   |  |-----------|  |  |        |    ...    |
    |buffer_end |         |   |  |     |     |  |  |        |           |
    |-----------|         |   |  |-----------|  |  |        |-----------|
    |chain      |         |   |  |     |     |  |  |        |write()    |
    |-----------|         |   |  |-----------|  |  |        |-----------|
    |file_no    |----------   |  |     |     |  |  |        |read()     |  
    +-----------+             +  +-----------+  |  -------->+-----------+
        FILE                  +-----------------+         open_file_descriptor


### Voir aussi

[[Virtual File System]]
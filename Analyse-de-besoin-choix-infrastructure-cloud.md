# Analyse du besoin
## Les besoins fonctionnels :

L’entreprise souhaite une délocalisation de ses services DNS, Web et mail dans le Cloud en proposant une solution d’hébergement qui conviennent au besoin.

## les besoins techniques:

¤ un cloud doit héberger toutes les services de l'entreprises et sera exploitée par plusieurs types d’utilisateurs c'est pour ça il doit contenir deux parties:

 -une privé pour les employés de l’entreprise et les utilisateurs des services internes.

 -l'autre public pour les Les clients de l’entreprise.

¤  l’intégration des critères "Développement Durable"  dans le choix effectué du cloud .

# Analyse de l'architecture

Il existe plusieurs types de modèle de cloud computing tels que : 

### Infrastructure en tant que service (Infrastructure as a Service, IaaS):
L'infrastructure en tant que service (IaaS) contient les blocs de construction fondamentaux de l'informatique dans le cloud et donne habituellement accès à des fonctionnalités de mise en réseau, à des ordinateurs (virtuels ou sur du matériel dédié) et à de l'espace de stockage de données.

### Plate-forme en tant que service (PaaS)
Grâce au service PaaS, les entreprises n'ont plus besoin de gérer l'infrastructure sous-jacente (en règle générale, le matériel et les systèmes d'exploitation) et vous pouvez vous concentrer sur le déploiement et la gestion de vos applications. Vous êtes ainsi plus efficace, car vous n'avez pas à vous soucier de l'approvisionnement des ressources, de la planification des capacités, de la maintenance logicielle, de l'application de correctifs ou de toute autre charge indifférenciée liée à l'exécution de votre application.

### Conteneurs as-a-service (CaaS)

Le CaaS (conteneurs as-a-service) est un service en paiement à l’utilisation basé sur le cloud qui donne aux entreprises le moyen de gérer leurs applications virtualisées, leurs clusters et leurs  afin de faciliter et d’accélérer les déploiements.

# Choix des solutions logicielles




# Synthèse de la solution finale et de son architecture 

¤Pour conclure je choisis le Caas grâce à sa flexibilité de l’entreprise et la éduction des coûts parce que l’utilisation de CaaS permet à une organisation de ne payer que les services utilisés, tels que l’équilibrage des charges, la planification et les instances de calcul. Le CaaS peut également aider les clients à réduire les coûts d’infrastructure, de licences logicielles et d’exploitation.

¤Je vais finalement choisir Azure Monitor  parce qu’il garde un œil proactif sur les performances des conteneurs et leur disponibilité.
Certaines des fonctionnalités populaires qu'il offre :
    • Interagit directement avec Docker, ce qui supprime la complexité et les API supplémentaires inutiles

    • Fournit une sécurité de niveau entreprise à exécuter Linux moderne et traditionnel ou des applications Windows dans un conteneur docker

    • Donne une distribution Linux personnalisée pour la meilleure expérience docker

    • Fonction d'auto-nettoyage et de guérison pour les conteneurs inutilisés et insalubres

    • Exécute le script docker-diagnose pour informer le personnel de support de docker si un problème est rencontré dans le rapport de bogue

    • Prend en charge les applications et les micro-services traditionnels
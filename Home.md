Guidelines

Vous devez soumettre votre projet sous la forme d'une archive au for-
mat .zip ou .tar.gz telle  que,  une  fois  l'archive  decompressee,  on  obtient  un fichier rapport.pdf et un sous-repertoire src contenant tous les  fichiers source Java ou OCaml. (Donc, ne creez pas de sous-repertoires danssrc.) Nommez les fichiers principal Main.java.
Privilegiez la correction vis-a-vis de la performance.
L'ecacite ne peut ^etre que secondaire vis-a-vis de la correction : en e et, l'ecacite d'un programme incorrect
n'a  aucun  sens.  En  particulier,  vous  pouvez  inserer  des  assertions assert (...) dans votre code, qui seront verifiees pendant l'execution.

Votre projet sera compilé comme suit:

cd src

javac *.java

Il sera éxécute comme suit

cd src

java -ea Main <argument> (<argument> - emc ou pavage)




N'optimisez pas prematurement

Ne cedez donc pas a la tentation de l'optimisation prematuree. Accordez la priorite a la clarte de votre code. Faites tout pour qu'il soit facile a modi er, de facon a pouvoir experimenter rapidement de nouvelles idees.

Testez

Un jeu de tests sera publie sur la page de suivi du projet [1]. N'hesitez pas
pour autant a ecrire vos propres tests.
Commencez t^ot, car un projet prend toujours plus de temps que ce que l'on cro^t.

Lors de l'expose

essayez dans la mesure du possible de ne pas repeter ce qui est
deja contenu dans ce sujet. Expliquez plut^ot vos contributions
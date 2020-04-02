## Introduzione

L'introduzione è la parte iniziale del progetto, in cui verrà creata una classe principale con il nome di "Space Invaders".
Questa classe è fondamentale per creare l'interfaccia grafica del progetto, dunque esse estenderà JFrame in modo da poter creare appunto la finestra.

Dopodichè, per fare in modo di terminare l'esecuzione del programma si dovrà aggiungere al costruttore della Classe SpaceInvaders: " this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE); ". 

In fine andremo a creare una nuova classe " Space " che estenderà la classe " Canvas ", canvas è la funzione che permetterà alla classe " Space " di disegnare lo spazio profondo.


## Step 1- Schermata statica di introduzione

In questo primo step andremo a creare la classe " Intro ", che estenderà la classe " Space " quindi definiremo il metodo paint() utilizzando " Override " e passeremo l'oggetto " Graphics (g) "  andando ad aggiungere elementi grafici alla schermata di gioco. Facendo ciò, agiremo sull'oggetto g e modificheremo il colore e le dimensioni della scritta da noi voluta.

Successivamente, creiamo un oggetto di tipo " Intro " nel costruttore della classe " SpaceInvaders ", così lo aggiungiamo alla nostra intefaccia grafica rendendolo visibile e utilizzando il metodo " run() " avvieremo l'introduzione.




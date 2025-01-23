# EL NOSTRE ALGORISME

Trobar l'amor a vegades requereix de tecnologia, i en aquest sentit, et presentem el nostre algorisme per aconseguir-ho!

## FILTRES

L'algorisme del IETinder filtrarà els següents aspectes:

- **Propi usuari**: evidentment no es selecciona la propia persona que ha iniciat sessió.
- **Preferencia sexual**: en funció d'heterosexual, homosexual o bisexual.
- **Distància**: l'usuari pot filtrar les persones en funció de la distància a la que es troben. El rang màxim en la nostra aplicació es de 200km. 
- **Rang d'edat**: l'usuari pot filtrar les persones en funció de la edat. Els rangs mínims i màxims són de 18 a 60.
- **Like**: En el cas de donar like a algú, la persona no tornará a sortir. 
- **Dislike**: Al donar dislike a algú, no tornarà a sortir passades les 3 hores.

## ORDENACIÓ

IETinder premia a la gent activa a la plataforma, per això, ordena a les persones del teu voltant seguint els següents criteris, de manera descendent:

- **Puntuació**: descrit següentment. 
- **Data d'última conexió i creació d'usuari**: per premiar l'activitat en la plataforma. 
- **Distància**: de més a prop a més lluny, seguint el filtre seleccionat. 

### PUNTUACIÓ

EL nostre algorisme té un clar objectiu: premiar la interacció i la activitat contínua mentre es valora l'éxit de la persona en la plataforma, aquest segon en menor mesura.

![Captura desde 2025-01-18 20-06-04](https://github.com/user-attachments/assets/d7c4b373-b176-4fa8-9b73-05188f4bfcbd)

La fórmula seria la següent:

Puntuació = ((Interaccions realitzades per l'usuari * 60%) + (Likes rebuts * 15%) + ((Likes rebuts / interacions totals (likes i dislikes) rebudes ) * 25%) * 75)

Aquesta taula d'exemple mostra l'impacte de cada apartat:

![Captura desde 2025-01-18 20-05-42](https://github.com/user-attachments/assets/bc6dd546-9a1e-44a2-ad84-d7225630fece)


 



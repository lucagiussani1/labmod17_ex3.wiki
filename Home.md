# BORDO DELLA VASCA
### con editable poly selezionare la faccia superiore e con il comando insert aggiungere un rettangolo di edges interni per creare una nuova faccia, estrudete verso il bassso la nuova faccia creando una cavità nel parallelepipedo
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/1.PNG)

# PARETI INCLINATE
### Creare l'inclinazione della parete della vasca selezionando la faccia inferiore e usando il comando comando scala per renderla più piccola. il comando scala deve esssere usato in modo differente a seconda degli assi perchè le pareti interne della vasca non hannno inclinazioni uguali
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/2.PNG)

# PROTUBERANZA LATERALE
### questo modello di vasca ha una parte più spessa su un lato, per crearla usare lo swift loop per creare una faccia da far avanzare rispetto al lato della vasca tramite il comando estrudi
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/3.PNG)

# BUCO PER LO SCARICO
### Con il comando swift loop creare 3 loop orizzontali e 3 loop verticali in corrispondenza di dove vogliamo creare il buco
Creare un cilindro con 8 lati cancellando tutte le facce tranne quella di fondo 
Con gli snap posizionare la faccia a 8 lati in mezzo ai 6 loop prima creati 
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/4.PNG)

# COMPLETAMENTO BUCO PER LO SCARICO
### Con il comando attach unire la faccia ad 8 lati con la vasca 
Cancellare le 4 facce create dall'intersezione dei loop in modo che si abbiano 8 edges esterni e 8 edges della faccia a 8 lati 
Unire l'ottagono con il resto dell'oggetto con bridge, agendo sui bordi corrispondenti tra l'ottagono e la vasca  
creare un bordo inerno all' ottagono con insert e estrudere verso il basso con una certa inclinazione con il comando bevel
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/5.PNG)

# COMPETAMENTO MODELLO 
### creare loop di supporto dove vogliamo rinforzare i bordi (in alternativa si può usare il comando crease, portando il valore a 1) aggiungere un turbosmooth con 3 iterazioni
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex3/master/img/tutorial/7.PNG)




# Matrice associata rispetto alle basi standard
1) Prendere i vettori dalle basi canoniche
Alcune basi canoniche
- $\mathbb{R}^3$: $e1=(1, 0, 0)$ $e2=(0, 1, 0)$ $e3=(0, 0, 1)$
- $\mathbb{R}^4$: $e1=(1, 0, 0, 0)$ $e2=(0, 1, 0, 0)$ $e3=(0, 0, 1, 0)$ $e4=(0, 0, 0, 1)$
- .....
 2) Per ciascun vettore sostituisco le coordinate 
Prendo per ciascuna equazione e i risultati che ottengo sono le colonne della matrice associata
Per esempio con questo esercizio con 3 polinomi in $\mathbb{R}^4 \rightarrow \mathbb{R}^3$
$$\varphi \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \begin{bmatrix} x_1 + 2x_2 - x_3 + 3x_4 \\ 2x_1 + 4x_2 - x_3 + 5x_4 \\ -x_1 - 2x_2 + 2x_3 - 4x_4 \end{bmatrix}$$

- **Per $e_1 = (1, 0, 0, 0)^T$** (prendi solo i coefficienti di $x_1$):
    
    $$\varphi(e_1) = \begin{bmatrix} 1 \\ 2 \\ -1 \end{bmatrix}$$
    
- **Per $e_2 = (0, 1, 0, 0)^T$** (prendi solo i coefficienti di $x_2$):
    
    $$\varphi(e_2) = \begin{bmatrix} 2 \\ 4 \\ -2 \end{bmatrix}$$
    
- **Per $e_3 = (0, 0, 1, 0)^T$** (prendi solo i coefficienti di $x_3$):
    
    $$\varphi(e_3) = \begin{bmatrix} -1 \\ -1 \\ 2 \end{bmatrix}$$
    
- **Per $e_4 = (0, 0, 0, 1)^T$** (prendi solo i coefficienti di $x_4$):
    
    $$\varphi(e_4) = \begin{bmatrix} 3 \\ 5 \\ -4 \end{bmatrix}$$
    Mettendo insieme tutti i pezzi finali la matrice risultante associata è:
    $$A = \begin{bmatrix} 1 & 2 & -1 & 3 \\ 2 & 4 & -1 & 5 \\ -1 & -2 & 2 & -4 \end{bmatrix}$$
# Trovare la dimensione del kernel 
Per trovare la dimensione del kernel usiamo il teorema del Rango. 
Prendiamo il numero di colonne totali nella matrice. 
Dobbiamo poi andare a ridurre la matrice con Gauss per poi andare a contare il numero di pivot totali. Quei numeri saranno il nostro rango della matrice. 
A questo punto $dim(ker)$ non è altro che la formula
$$dim(ker)=nColonne - rango$$
# Trovare la base del kernel
Per trovare la base del kernel devo risolvere $Ax = 0$ con la radice ridotta a scalini dopo Gauss. 
1) Scrivo tutto a sistema (prendo i coefficienti rimasti nella matrice a scalini e li metto come equazione = 0)
2) Isolo eventuali variabili con pivot e le altre le segno come costanti (usando per esempio s o t)
3) Scrivo il vettore generico separando i coefficienti e le costanti. Le matrici che ottengo saranno la base del kernel
### Esempio:
$$\begin{bmatrix} 1 & 2 & -1 & 3 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$$$\begin{cases} x_1 + 2x_2 - x_3 + 3x_4 = 0 \\ x_3 - x_4 = 0 \end{cases}$$$$\begin{cases} x_3 = s \\ x_1 = -2t + s - 3s = -2t - 2s \end{cases}$$$$\begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \begin{bmatrix} -2t - 2s \\ t \\ s \\ s \end{bmatrix} = t \begin{bmatrix} -2 \\ 1 \\ 0 \\ 0 \end{bmatrix} + s \begin{bmatrix} -2 \\ 0 \\ 1 \\ 1 \end{bmatrix}$$$$\mathcal{B}(\ker(\varphi)) = \left\{ \begin{bmatrix} -2 \\ 1 \\ 0 \\ 0 \end{bmatrix}, \begin{bmatrix} -2 \\ 0 \\ 1 \\ 1 \end{bmatrix} \right\}$$
# Trovare dimensione Immagine
Per trovare la dimensione dell'immagine basta trovare il rango della funzione, uguale al numero di pivot presenti dopo la riduzione con Gauss di una matrice (numero pivot = rango)

# Trovare una base dell'Immagine
1) Individuo i pivot all'interno della matrice ridotta con Gauss
2) Mi segno in quali colonne della matrice ridotta sono questi pivot
3) Prendo dalla matrice originale le stesse colonne che mi sono segnato
4) La base è l'insieme di queste colonne
#### Esempio
$$\begin{bmatrix} \mathbf{1} & 2 & -1 & 3 \\ 0 & 0 & \mathbf{1} & -1 \\ 0 & 0 & 0 & 0 \end{bmatrix}$$

I pivot sono nella **1ª colonna** e nella **3ª colonna**.
$$A = \begin{bmatrix} \mathbf{1} & 2 & \mathbf{-1} & 3 \\ \mathbf{2} & 4 & \mathbf{-1} & 5 \\ \mathbf{-1} & -2 & \mathbf{2} & -4 \end{bmatrix}$$$$\mathcal{B}(\text{Im}(\varphi)) = \left\{ \begin{bmatrix} 1 \\ 2 \\ -1 \end{bmatrix}, \begin{bmatrix} -1 \\ -1 \\ 2 \end{bmatrix} \right\}$$
# Iniettività di un'applicazione lineare
È iniettiva se e solo se il kernel ha solo come elemento il vettore nullo, quindi
$$dim(ker) = 0$$
guardare [[Eserciziario#Trovare la dimensione del kernel]]

# Suriettività di un'applicazione lineare
È suriettiva se e solo se l'immagine coincide con lo spazio di arrivo $$\dim(\text{Im}(\varphi)) = \dim(W)$$
#### Esempio: 
Se il mio arrivo è $\mathbb{R}^3$ (quindi dimensione 3) ma ho come dimensione immagine 2, l'applicazione non è suriettiva

# Base di $U \cap W$ dove $U = Span(u_1, .., u_n), W = Span( w_1, ..., w_n)$  
Un vettore sta nell'intersezione solo se si può scrivere come combinazione lineare di U e di W.  
1) Guardare ad occhio U e W, se dentro ci stanno vettori multipli, li elimino e tengo solo la forma base.  
2) Costruisco la matrice, a sinistra tutti i termini di W e a destra i termini di U ($v_1 | v_2 | -v_3 | -v_4$)  
3) Algoritmo di Gauss  
4) Risolvo il sistema (su x, y, z, t, ...)  
5) A questo punto pongo la variabile libera spesso a 1 (dipende dal segno come lo voglio) e considero $xv_1$ e $yv_2$ per l'equazione.  
6) Prendo i vettori della base che mi rimangono nell'equazione (ex con y=0 e x=1, allora prenderò solo v1. ) Anche qua posso cambiare il segno in base a come mi torna comodo  
  
# Dimensione dell'intersezione con parametro ($dim(U \cap W) = k$)  
#### Ragionamento sulle dimensioni ($dim(W) = dim(U \cap W)$)  
1) Calcolo la dimensione di W (conto i vettori linearmente indipendenti)  
2) Essendo $dim(W) = dim(U \cap W)$ allora $U \cap W = W$  
3) Trovo la dimensione massima di U (massimo numero di vettori non linearmente indipendenti). A questo punto metto U = W.  
4) Risolvo l'equazioni per tutti i vettori di U che devono appartenere a W (di solito 2 equazioni) $zv_3 + tv_4 = v_2$  
5) Controllo se la soluzione trovata non va in contrasto con situazioni precedentemente smentite o se per la soluzione trovata la dimensione di U non vada a rimpicciolirsi rispetto al massimo (o quello impostato per l'equazione)  
#### Formula di Grassman  
Utilizzo $dim(U \cap W) = dim(U) + dim(W) - dim(U+W)$  
  
  
# Dimensione di V considerando $V = Span(A_1, A_2, A_3, ....)$  
1) Prendo le matrici e le stendo in linea una sopra l'altra  
2) Costruisco la matrice risultante mettendole una sopra l'altra  
3) Algoritmo di Gauss  
4) Conto i Pivot e le righe nulle e quindi trovo se le matrici iniziali sono indipendenti  
  
# Dimensione di $V \cap W$ considerando riga nulla di $W$ con $V$ Insieme di matrici  
1) Costruisco la matrice di equazioni tramite la combinazione lineare delle matrici di V $$X = aA_1 + bA_2 + cA_3$$  
2) Impongo la riga sopra o sotto in base alla traccia a 0 (quindi sistema con le due equazioni uguali a 0) e trovo la risposta (la dimensione è uguale al numero di parametri liberi)  
# Dimensione di $V + W$ considerando riga nulla di $W$ con $V$ Insieme di matrici  
Uso la formula di Grassman $$dim(V+W) = dim(V)+dim(W) - dim(V \cap W)$$  
1) Trovo la dimensione di W (spesso 2 parametri liberi avendo riga nulla)  
2) Trovo la dimensione di V  
3) Trovo al dimensione di $V \cap W$  
4) Applico la formula
# Dimensione kernel conoscendo Immagini e dominio-codominio  
1) Osservo le immagini e controllo che siano linearmente indipendenti.  
2) In caso positivo posso dire che la dimensione dell'immagine è la potenza di R relativa al codominio.  
3) A questo punto posso prenderei l teorema del rango $$dim(\mathbb{R}^n) = dim(ker) + dim(Im)$$  
4) Sostituisco i valori e calcolo la dimensione  
# Calcolare un vettore senza conoscere la formula esplicita  
1) Prendo il vettore e lo scrivo come combinazione lineare dei vettori di partenza  
2) Quindi creo un'equazione con i vettori di partenza con la classica formula  
3) Se il sistema è vero allora posso dire che in base ai valori di a, b, .... il vettore che ho diventa $av1 + bv2$  
4) sostituisco i risultati noti delle immagini e trovo il risultato  
5) Esempio sotto  
$$a \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} + b \begin{bmatrix} 2 \\ 3 \\ 4 \end{bmatrix} = \begin{bmatrix} 8 \\ 13 \\ 18 \end{bmatrix}$$  
$$\begin{cases} a + 2b = 8 \\ 2a + 3b = 13 \\ 3a + 4b = 18 \end{cases}$$  
$$2(8 - 2b) + 3b = 13 \implies 16 - 4b + 3b = 13 \implies -b = -3 \implies b = 3$$  
$$a = 8 - 2(3) = 2$$  
$$3(2) + 4(3) = 6 + 12 = 18 \quad \text{(Corretto!)}$$  
$$\phi\left(\begin{bmatrix} 8 \\ 13 \\ 18 \end{bmatrix}\right) = \phi(2v_1 + 3v_2) = 2\phi(v_1) + 3\phi(v_2)$$  
$$2 \begin{bmatrix} 2 \\ 1 \end{bmatrix} + 3 \begin{bmatrix} 2 \\ 4 \end{bmatrix} = \begin{bmatrix} 4 \\ 2 \end{bmatrix} + \begin{bmatrix} 6 \\ 12 \end{bmatrix} = \begin{bmatrix} 10 \\ 14 \end{bmatrix}$$  
# Risolubilità di sistemi al variare di k 
Se devo trovare al variare di k se un sistema ha soluzione unica, infinite soluzioni o nessuna soluzione. 
Logicamente guardo le variabili e la dimensione dell'arrivo, se vedo che ci sono più variabili che dimensioni so per certo che almeno una delle variabili sarà libera e quindi porta a non poter avere soluzione unica, detto questo vado a controllare se ne ha infinite o nessuna. 
1) Prendo le equazioni e le metto in una matrice $(A | b)$
2) Riduco con Gauss
3) Controllo che non ci siano righe impossibili ($0=c$), in caso contrario il sistema non ha soluzioni
4) Controllo il pivot e risolvo il sistema
A questo punto abbiamo 3 casi 
- Pivot a destra della barra: sistema incompatibile 
- Nessun pivot a destra e $r=m$: 1 soluzione
- Nessun pivot a destra della barra e $r<m$: infinite soluzioni

# Scrittura dell'insieme delle soluzioni per un valore fisso k 
Dopo aver ridotto la matrice a scalini (usando Gauss), sostituisco il valore fisso di k alla variabile k nella matrice. a questo punto seguo i seguenti passaggi:
1) Individuo i pivot e le variabili libere (assegno alle v.l. dei parametri come s, t, u ecc)
2) Riscrivo il sistema ridotto in equazioni algebriche (imposto il sistema)
3) Ricavo tutte le variabili dipendenti e parametri liberi
4) Assemblo il vettore in colonna scrivendo al posto di ogni incognita il valore relativo trovato
5) A questo punto scompongo e trovo le particolari e le omogenee
#### Esempio
$$\begin{pmatrix} \boxed{1} & 3 & 0 & -2 & \mid & 5 \\ 0 & 0 & \boxed{1} & 4 & \mid & -1 \end{pmatrix}$$
Colonne $2$ e $4$ senza pivot $\implies$ **$y = s$** e **$t = u$** (con $s, u \in \mathbb{R}$).
$$\begin{cases} x + 3y - 2t = 5 \\ z + 4t = -1 \end{cases} \implies \begin{cases} z = -1 - 4u \\ x = 5 - 3s + 2u \end{cases}$$
$$\begin{bmatrix} x \\ y \\ z \\ t \end{bmatrix} = \begin{bmatrix} 5 - 3s + 2u \\ s \\ -1 - 4u \\ u \end{bmatrix} = \underbrace{\begin{bmatrix} 5 \\ 0 \\ -1 \\ 0 \end{bmatrix}}_{\text{Particolare}} + s \underbrace{\begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix}}_{\text{Omogenea 1}} + u \underbrace{\begin{bmatrix} 2 \\ 0 \\ -4 \\ 1 \end{bmatrix}}_{\text{Omogenea 2}}, \quad s, u \in \mathbb{R}$$

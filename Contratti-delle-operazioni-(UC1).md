# CO1: requestInfo

**Operazione** dinfo()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** 
* L'addetto ha effettuato il login 

**Postcondizioni** 
* E' stato creata un'istanza ord di tipo **TransportOrder** ( creazione istanza )
* ord è stata associata con maitre  ( associazione formata )

# CO2: requestFunctions

**Operazione** dfunc()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** L'addetto ha effettuato il login 

**Postcondizioni** 
* E' stata creata un'istanza addr di tipo **Address** ( creazione istanza )
* E' stato associato order con addr ( associazione formata )
* E' stata creata un'istanza path di tipo **Path** ( creazione istanza )
* E' stato associato order con path ( associazione formata )
* E' stato inizializzato l'attributo path.addressDestination con la geometria del path ( modifica attributo )

# CO3: requestVoltage

**Operazione** checkVoltage()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** L'addetto ha effettuato il login 

**Postcondizioni** 

* E' stata istanziata la classe carr di tipo **Carrier**  ( creazione istanza )
* E' stata istanziata la classe prod di tipo **Product**  ( creazione istanza )
* E' stato associato prod con carr ( associazione formata )
* E' stato associato carr con order ( associazione formata )
* E' stato modificato l'attributo carr.orderId ( modifica attributo )
* E' stata istanziata la classe price di tipo **Price** ( creazione di istanza )
* E' stata associata price con order ( associazione formata )


# CO4: requestTime

**Operazione** checkTime()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** L'addetto ha effettuato il login 

**Postcondizioni** 
*Le post-condizioni per questa operazione vengono rimandate alla prossima iterazione.


# CO5: requestTemperature

**Operazione** checkTemperature()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** L'addetto ha effettuato il login 

**Postcondizioni** 
*Le post-condizioni per questa operazione vengono rimandate alla prossima iterazione.



# CO6: checkReachability

**Operazione** checkReachability()

**Riferimenti** caso d'uso: Richiedi info

**Precondizioni** L'addetto ha effettuato il login 

**Postcondizioni** 
*Le post-condizioni per questa operazione vengono rimandate alla prossima iterazione.
#Applicazione#
**Document Vision 1.0**

## Introduzione

Questo documento di visione riguarda il progetto Remote devices control. Verrà realizzato un software di tipo client-server ideato per una società che fornisce energia elettrica. Questo software viene creato per aiutare gli addetti alle reti elettriche per trovare e diagnosticare un guasto in maniera veloce.

**Perché tale applicazione?**
Allo stato attuale i tecnici, per rilevare un guasto o per verificare lo stato di un dispositivo della rete, sono costretti a recarsi sul posto e controllarli uno ad uno fisicamente oppure facendosi aiutare dal personale in ufficio, con conseguente dispendio di tempo e disagio sia per gli addetti ai lavori, sia per gli utenti della rete. Tramite questa applicazione (web e android) invece è possibile controllare da qualsiasi posto e in qualsiasi momento lo stato dei dispositivi della rete. Oltre a risparmiare tempo sulle operazioni di diagnostica permette una migliore distribuzione del personale dato che il numero di membri per squadra può essere ridotto.

## Obiettivi del software

Questo software si pone l'obiettivo di velocizzare le operazioni di diagnostica dei guasti nella rete permettendo una immediata interrogazione dei dispositivi da qualsiasi posizione.

Il core software deve essere flessibile in quanto deve gestire e smistare richieste che arrivano da più addetti contemporaneamente e che hanno bisogni diversi. In più deve essere efficiente nello smistare tali richieste e non consumare troppe risorse al crescere degli utenti e delle richieste.

## Stakeholder e Utenti

In questo progetto tra gli Stakeholders fondamentali si identificano i fruitori finali dei servizi, come ad esempio gli addetti alla manutenzione della rete o il personale in ufficio. Questi individui sono coloro che fanno partire la catena di eventi al quale il software deve rispondere. L’obbiettivo finale del software, per il soddisfacimento dei bisogni degli Stakeholders, è quello di fornire rapidamente le informazioni richieste da questi.

Una fetta degli utenti del software sono gli addetti delle imprese che vogliono usufruire di un servizio di diagnostica della rete. Questi hanno bisogno di un’interfaccia che gli permetta, in maniera pratica e veloce, nascondendo tutta la complessità che si cela dietro queste operazioni, di avere delle informazioni riguardo i loro dispositivi.
L’altra fetta di utenti è rappresentata dal personale in ufficio dell’azienda. Tra questi possiamo menzionare l’amministratore di sistema e gli addetti alla rete (si occupano di monitorare la rete e di inviare squadre di manutenzione, simili agli addetti sul campo).
Gli utenti sono ora meglio descritti nella seguente tabella.

|Utente        | Descrizione     | Responsabilità  |
| ------------- |:-------------| :-----|
| Addetto      | Utente che richiede informazioni riguardo un dispositivo| Utente che esegue richieste|
| Amministratore del sistema     |  Gestisce i permessi per l’accesso al software dei vari utenti. Gestisce il DB dei dispositivi. |   Gestisce i permessi per l’accesso al software dei vari utenti ed il DB.|
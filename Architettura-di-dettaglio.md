## Intento 

Il sito dovrà avere un database composto dalle seguenti tabelle relazionate in tale modo:
* professori - classi, M:N
* professori - materie, M:N
* materie - domande, 1:N
* materie - voti, M:N
* alunni - voti, 1:N
* classi - alunni, 1:N


Le tabelle sono composte da i seguenti elementi(PK indica le primary key, FK le foreign key):

* Alunni(PK id alunno, FK id_classe, nome, cognome, data_nascita, codice_fiscale)
* appartengono - tabella per relazione M:N(id_appartengono, id_professore, id_classe)
* Classi(PK id_classe, aula, indirizzo)
* distribuiscono - tabella per relazione M:N(id_distribuiscono, id_voto, id_materia)
* Domande(PK id_domanda, FK id_materia, tipologia, descrizione, argomento)
* elencano - tabella per relazione M:N(id_elencano, id_professore, id_domanda)
* gestiscono -tabella per relazione M:N(id_gestiscono, id_alunne, id_professore)
* insegnano - tabella per relazione M:N(id_insegnano, id_professore, id_materia)
* Materie(PK id_materia, nome_materia) 
* Professori(PK id_professore, nome, cognome, data_nascita, username, password)
* Voti(PK id_voto, FK id_alunno, valutazione, tipologia)

![Diagramma](https://github.com/Andrea-Ientile-JCMaxwell-5BI/Progetto-Esame-Matura-2017-Siti-con-Database/blob/master/Documenti_Pianificazione/diagrammaa.png)

Il sito web sarà composto da varie pagine, la pagina di accesso è composta da due bottoni(registrazione, login) che permettono di scegliere se registrasi o effettuare l'accesso, dopo aver effettuato il login o la registrazione(e in seguito accesso) si verrà indirizzati verso la pagina home dove tramite la disposizione di quattro bottoni sarà possibile accedere alle diverse funzioni del sito nominate: gestione classi, gestione alunni, gestione professore e gestione domande.







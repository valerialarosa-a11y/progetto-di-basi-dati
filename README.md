CREATE DATABASE Parchi_Italiani;

-- 1. Eliminazione Trigger e Funzioni
DROP TRIGGER IF EXISTS trg_aggiorna_media ON feedback;
DROP FUNCTION IF EXISTS aggiorna_media_voti();

-- Elimina le tabelle esistenti
DROP TABLE IF EXISTS feedback, presenza, presenza_2025, presenza_2026, 
abilitazione_guida, visita_guidata, itinerario, struttura_ricettiva, guida_abilitata, utente_visitatore, parco CASCADE;

-- Elimina i tipi enum esistenti
DROP TYPE IF EXISTS categoria_utente CASCADE;
DROP TYPE IF EXISTS stato_prenotazione CASCADE;
DROP TYPE IF EXISTS difficolta_itinerario CASCADE;
DROP TYPE IF EXISTS modalita_itinerario CASCADE;
DROP TYPE IF EXISTS tipologia _parco CASCADE;
DROP TYPE IF EXISTS regioni_italia CASCADE;


-- Creazione dei tipi enumerati
CREATE TYPE categoria_utente AS ENUM ('Senior', 'Bambino', 'Gruppo Scolastico', 'Altro');
CREATE TYPE stato_prenotazione AS ENUM ('Richiesta', 'Accettata', 'Rifiutata');
CREATE TYPE difficolta_itinerario AS ENUM ('Bassa', 'Media', 'Alta', 'Expert');
CREATE TYPE modalita_itinerario AS ENUM ('bici', 'cavallo', 'canoa', 'barca', 'a piedi', 'auto', 'sci', 'bus');
CREATE TYPE tipologia_parco AS ENUM (' Parchi_nazionali', 'Parchi_naturali', 'Riserve_naturali', 'Zone_umide_internazionale', Aree_reperimento_terrestri', 'Aree_reperimento_marine');
CREATE TYPE regioni_italia AS ENUM (‘Abruzzo’, ‘Basilicata’, ‘Calabria’, ‘Campania’, ‘Emilia_Romagna’, ‘Friuli_Venezia_Giulia’, ‘Lazio’, ‘Liguria’, ‘Lombardia’, ‘Marche’, ‘Molise’, ‘Piemonte’, ‘Puglia’, ‘Sardegna’, ‘Sicilia’, ‘Toscana’, ‘Trentino_Alto_Adige’, ‘Umbria’, ‘ValDAosta’, ‘Veneto’);

-- 1. Parco
CREATE TABLE parco (
    ID_parco VARCHAR(20) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    regione regioni_italia NOT NULL,
    tipologia tipologia_parco NOT NULL,
   Ente_Gestore VARCHAR(100),
    Sup_Terrestre DECIMAL(10,2),
    Sup_Marina DECIMAL(10,2),
    Km_Costa DECIMAL(10,2),
    cets_flag BOOLEAN DEFAULT FALSE,
    valutazione_media_parco DECIMAL(3,2) DEFAULT 0
);

-- 2. Utente
CREATE TABLE utente_visitatore (
    username VARCHAR(30) PRIMARY KEY,
    password VARCHAR(255) NOT NULL,
    categoria categoria_utente NOT NULL
);

-- 3. Guida 
CREATE TABLE guida_abilitata,(
    licenza VARCHAR(20) PRIMARY KEY,
    nome VARCHAR(50) NOT NULL,
    cognome VARCHAR(50) NOT NULL,
    disponibilita TEXT
);

-- 4. Struttura Ricettiva
CREATE TABLE struttura_ricettiva (
   ID_Struttura SERIAL PRIMARY KEY,
   nome VARCHAR(100) NOT NULL,
   via VARCHAR(100),
	civico VARCHAR(10),
	citta VARCHAR(50) ,
	telefono VARCHAR(20),
	email VARCHAR(100),
	servizi VARCHAR(100),
	trattamenti VARCHAR(100),
       stato stato_prenotazione,	
	parcheggio_Flag BOOLEAN DEFAULT FALSE,
	CETS_Flag BOOLEAN DEFAULT FALSE,
CONSTRAINT user_valid_email CHECK (E_Mail ~*'^[A-Za-z0-9._+%-]+@[A-Za-z0-9.-]+\.[A-Za-z]+$'),
CONSTRAINT user_valid_telephone_number CHECK (Numero_di_telefono ~* '^\+39[0-9]+$'),
fk_ID_parco VARCHAR(20) REFERENCES parco (ID_parco) ON DELETE CASCADE
);

-- 5. Itinerario
CREATE TABLE itinerario (
    ID_itinerario SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    segnaletica VARCHAR(50),
    modalita modalita_itinerario NOT NULL,
    partenza VARCHAR(50), 
    difficolta difficolta_itinerario,
    lunghezza DECIMAL(10,2),
    tempo_stimato INTERVAL, 
    valutazione_media_itinerario DECIMAL(3,2) DEFAULT 0,
    fk_ ID_parco VARCHAR(20) REFERENCES parco(ID_parco) ON DELETE CASCADE
);

-- 6. Visita Guidata
CREATE TABLE visita_guidata (
    id_visita serial PRIMARY KEY,
    data DATE NOT NULL,
    Ora TIME NOT NULL,
    Max_Partecipanti INT NOT NULL,
    Stato VARCHAR(20),
    FOREIGN KEY (Itinerario) REFERENCES ITINERARIO(ID_Itinerario),
    FOREIGN KEY (Licenza) REFERENCES GUIDA_ABILITATA(Licenza)
);
-- 7. Presenza (PARTIZIONATA PER ANNO)
CREATE TABLE presenza (
    id_presenza SERIAL,
    data_presenza DATE NOT NULL,
    ora_ingresso TIME,
    ora_uscita TIME,
    username VARCHAR(30) REFERENCES visitatore(username),
    codice_area VARCHAR(20) REFERENCES area_protetta(codice_area),
    PRIMARY KEY (id_presenza, data_presenza)
 
-- La data è nella PK per il partizionamento
) PARTITION BY RANGE (data_presenza);

-- Creazione fisica delle partizioni
CREATE TABLE presenza_2025 PARTITION OF presenza
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

CREATE TABLE presenza_2026 PARTITION OF presenza
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- 8. Feedback (con vincolo XOR per Itinerario o Guida)
CREATE TABLE feedback (
    id_feedback SERIAL PRIMARY KEY,
    stelle INTEGER CHECK (stelle >= 1 AND stelle <= 5),
    commento TEXT,
    username VARCHAR(30) REFERENCES utente(username),
    fk_itinerario INTEGER REFERENCES itinerario(id_itinerario),
    fk_guida VARCHAR(20) REFERENCES guida(licenza),
    CONSTRAINT target_feedback_check CHECK (
        (fk_itinerario IS NOT NULL AND fk_guida IS NULL) OR 
        (fk_itinerario IS NULL AND fk_guida IS NOT NULL)
    )
);
CREATE OR REPLACE FUNCTION aggiorna_media_voti()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE itinerario
    SET valutazione_media_itinerario = (
        SELECT AVG(stelle) FROM feedback WHERE fk_itinerario = NEW.fk_itinerario
    )
    WHERE id_itinerario = NEW.fk_itinerario;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_aggiorna_media
AFTER INSERT OR UPDATE ON feedback
FOR EACH ROW
WHEN (NEW.fk_itinerario IS NOT NULL)
EXECUTE FUNCTION aggiorna_media_voti();

3.2	DML di Popolamento di tutte le tabelle del Database
-- Inserimento parco (Tabella parco)

INSERT INTO parco (ID_parco, nome, regione, tipologia_parco, Ente_Gestore, cets_Flag) 
VALUES 
('P-GRANP', 'Parco Nazionale Gran Paradiso', 'Valle d''Aosta/Piemonte', 'Nazionale', 'Ente Parco Gran Paradiso', TRUE),
('P-STELV', 'Parco Nazionale dello Stelvio', 'Lombardia/Trentino', 'Nazionale', 'Comitato di Gestione Stelvio', TRUE);

-- Inserimento Utenti (Tabella Utente_Visitatore)

INSERT INTO utente_visitatore (username, password, categoria) 
VALUES 
('luca_trek', 'hash_password_123', 'Senior');
('marco_trek', 'pbkdf2:sha256:250000$xyz...', 'Altro'),
('scuola_elementare_roma', 'pbkdf2:sha256:250000$abc...', 'Gruppo Scolastico'),
('elena_nature', 'pbkdf2:sha256:250000$123...', 'Bambino');

-- Inserimento presenza (finirà automaticamente nella partizione 2026)

INSERT INTO presenza (data_presenza, ora_ingresso, username, ID_parco)
VALUES ('2026-05-20', '09:00:00', 'luca_trek', 'PARCO_GRANP');

-- Inserimento Guide (Tabella Guida_Abilitata)

INSERT INTO guida_abilitata (licenza, nome, cognome, disponibilita) 
VALUES 
('LIC-001', 'Giovanni', 'Rossi', 'Lunedì-Venerdì'),
('LIC-002', 'Anna', 'Bianchi', 'Sempre disponibile su prenotazione');

-- Inserimento Strutture Ricettive

INSERT INTO struttura_ricettiva (nome, via, citta, telefono, email, fk_ID_parco)
VALUES 
('Rifugio Alpino', 'Via delle Vette 10', 'Cogne', '+390165123456', 'info@rifugioalpino.it', 'P-GRANP'),
('Hotel Stelvio', 'Piazza Roma 1', 'Bormio', '+390342987654', 'prenotazioni@stelviohotel.it', 'P-STELV');

-- Inserimento Itinerari

INSERT INTO itinerario (nome, segnaletica, modalita, difficolta, fk_ID_parco)
VALUES 
('Sentiero dello Stambecco', 'Bianco-Rosso', 'A piedi', 'Media', 'P-GRANP'),
('Alta Via n.1', 'Triangolo giallo', 'A piedi', 'Alta', 'P-GRANP'),
('Percorso Laghi Ghiacciati', 'Segnavia 102', 'Ciaspole', 'Expert', 'P-STELV');

-- Inserimento Visite Guidate
INSERT INTO visita_guidata (data, ora, Max_Partecipanti, Stato, fk_itinerario, fk_guida)
VALUES 
('2026-05-20', '09:00:00', 20, 'Programmabile', 1, 'LIC-001'),
('2026-06-15', '10:30:00', 15, 'Programmabile', 3, 'LIC-002');

-- Inserimento Presenze (Verranno smistate nelle partizioni 2025/2026)
INSERT INTO presenza (data_presenza, ora_ingresso, ora_uscita, username, codice_area)
VALUES 
('2025-08-10', '08:30:00', '17:00:00', 'marco_trek', 'P-GRANP'),
('2026-01-12', '10:00:00', NULL, 'elena_nature', 'P-STELV');

-- Inserimento Feedback (Attiva automaticamente il TRIGGER di calcolo media)
-- Feedback per Itinerario
INSERT INTO feedback (stelle, commento, username, fk_itinerario)
VALUES 
(5, 'Paesaggi mozzafiato, sentiero ben segnalato!', 'marco_trek', 1),
(4, 'Un po faticoso ma ne vale la pena.', 'elena_nature', 1);

-- Feedback per Guida (XOR constraint: fk_itinerario deve essere NULL)
INSERT INTO feedback (stelle, commento, username, fk_guida)
VALUES 
(5, 'Giovanni è una guida preparatissima e molto simpatica.', 'scuola_elementare_roma', 'LIC-001');

3.3  Qualche operazione di cancellazione e modifica
--  Operazione di aggiunta recensione non corretta (non rispetta il vincolo sulle stellette, che devono essere comprese tra 0 e 5)
INSERT INTO  utente_ visitatore (username, password, categoria) 
VALUES
 ('trekker_montano_26', 'password_sicura_789', 'Altro');

-- Operazione di aggiunta di un utente corretta (rispetta tutti i vincoli)
INSERT INTO feedback (stelle, commento, username, fk_itinerario)
VALUES (5, 'Sentiero incredibile, merita più del massimo!', 'trekker_montano_26', 1);

-- Operazione prenotazione soggiorno rifiutata perché non disponibile
--  a. Invio richiesta
INSERT INTO  soggiorno (data_inizio, data_fine, num_ospiti, stato, username, id_struttura)
VALUES
 ('2026-08-01', '2026-08-07', 2, 'Richiesta', 'marco_trek', 1);

-- b. Rifiuto dalla struttura ricettiva
UPDATE Struttura_ricettiva
SET stato_prenotazione = 'Rifiutata' 
WHERE ID_Struttura = 101; 
-- Assumendo che 101 sia l'ID della prenotazione appena creata 
CHECK (stato_prenotazione IN ('Richiesta', 'Accettata', 'Rifiutata'));

-- Operazione di cancellazione di una struttura dalla tabella Struttura_ricettiva
DELETE FROM  Struttura_ricettiva
WHERE Nome = ‘hotel GranParadiso’;
# progetto-di-basi-dati
progetto di basi dati  mai valutata


Modellizzare la struttura di una tabella per memorizzare tutti i dati riguardanti delle auto usate messe in vendita da un concessionario

id ( PK BIGINT AI UNIQUE NOTNULL ) INDEX

vin ( CHAR(17) NOTNULL UNIQUE ) — Vehicle Identification Number (il telaio)

plate ( VARCHAR(10) NOTNULL UNIQUE ) — Targa del veicolo

brand ( VARCHAR(20) NOTNULL ) INDEX — Es: Fiat, BMW, Tesla

fuel_type ( VARCHAR(10) NOTNULL ) — Benzina, Diesel, Elettrica, Ibrida

color ( VARCHAR(10) NULL )

? seats — Numero di posti

? doors — Numero di porte

DB utilizzato (versione codice pgAdmin4)<br>

CREATE TABLE public.comuni<br>
(<br>
    codice character varying COLLATE pg_catalog."default",<br>
    provincia character varying COLLATE pg_catalog."default",<br>
    comune character varying COLLATE pg_catalog."default"<br>
)<br>
<br>
CREATE TABLE public.persona<br>
(<br>
    identificativo integer NOT NULL, -- _is auto_increment_<br>
    cognome character varying COLLATE pg_catalog."default",<br>
    nome character varying COLLATE pg_catalog."default",<br>
    sesso character(1) COLLATE pg_catalog."default",<br>
    luogo_nascita character varying COLLATE pg_catalog."default",<br>
    provincia character(2) COLLATE pg_catalog."default",<br>
    data_nasc date,<br>
    codicefiscale character varying(16) COLLATE pg_catalog."default",<br>
    CONSTRAINT persona_pkey PRIMARY KEY (identificativo)<br>
)


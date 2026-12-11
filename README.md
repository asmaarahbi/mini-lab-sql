-- ==========================================
-- MINI-LAB SQL : MA VIDÉOTHÈQUE
-- ==========================================

-- MISSION 1 : CRÉATION DE LA BASE DE DONNÉES

CREATE DATABASE videotheque;
USE videotheque;


-- MISSION 2 : CRÉATION DE LA TABLE FILMS

CREATE TABLE films (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titre VARCHAR(150) NOT NULL,
    realisateur VARCHAR(100) NOT NULL,
    anne INT NOT NULL,
    genre VARCHAR(50),
    duree_min INT,
    note DECIMAL(3,1),
    vu BOOLEAN DEFAULT FALSE,
    date_ajout DATE
);

-- Afficher la structure de la table
DESCRIBE films;


-- MISSION 3 : INSERTION DES FILMS

-- Ajouter le premier film
INSERT INTO films (titre, realisateur, anne, genre, duree_min, note, vu, date_ajout)
VALUES ('Titanic', 'James Cameron', 1997, 'Drame', 195, 9.0, TRUE, '2026-12-11');

-- Ajouter plusieurs films
INSERT INTO films (titre, realisateur, anne, genre, duree_min, note, vu, date_ajout)
VALUES
('Inception', 'Christopher Nolan', 2010, 'Science-fiction', 148, 9.0, TRUE, '2026-12-11'),
('Avatar', 'James Cameron', 2009, 'Science-fiction', 162, 8.5, TRUE, '2026-12-11'),
('Joker', 'Todd Phillips', 2019, 'Drame', 122, 8.5, TRUE, '2026-12-11'),
('Gladiator', 'Ridley Scott', 2000, 'Action', 155, 8.0, TRUE, '2026-12-11'),
('Interstellar', 'Christopher Nolan', 2014, 'Science-fiction', 169, NULL, FALSE, '2026-12-11'),
('Barbie', 'Greta Gerwig', 2023, 'Comedie', 114, NULL, FALSE, '2026-12-11'),
('L''Origine du monde', 'Gustave Courbet', 1866, 'Drame', 100, 7.0, TRUE, '2026-12-11');

-- Afficher tous les films
SELECT * FROM films;


-- MISSION 4 : AFFICHAGE ET FILTRAGE DES FILMS

-- Afficher uniquement les titres et les années
SELECT titre, anne FROM films;

-- Afficher les films du genre Comedie
SELECT * FROM films
WHERE genre = 'Comedie';

-- Afficher les films ayant une note supérieure ou égale à 8
SELECT * FROM films
WHERE note >= 8;

-- Afficher les films non vus
SELECT * FROM films
WHERE vu = FALSE;

-- Afficher les films sortis avant ou en 2010
SELECT * FROM films
WHERE anne <= 2010;

-- Afficher les films dont le titre contient "in"
SELECT * FROM films
WHERE titre LIKE '%in%';

-- Afficher les films sans note
SELECT * FROM films
WHERE note IS NULL;


-- MISSION 5 : TRI ET LIMITATION DES RÉSULTATS

-- Trier les films par année décroissante
SELECT * FROM films
ORDER BY anne DESC;

-- Afficher les trois films ayant les meilleures notes
SELECT * FROM films
ORDER BY note DESC
LIMIT 3;

-- Compter les films non vus
SELECT COUNT(*) AS total
FROM films
WHERE vu = FALSE;


-- MISSION 6 : MODIFICATION DES FILMS

-- Marquer un film comme vu
UPDATE films
SET vu = TRUE
WHERE id = 7;

-- Modifier le titre du film numéro 4
UPDATE films
SET titre = 'Joker'
WHERE id = 4;

-- Ajouter 10 minutes à la durée du film numéro 7
UPDATE films
SET duree_min = duree_min + 10
WHERE id = 7;

-- Vérifier les modifications
SELECT * FROM films;


-- MISSION 7 : SUPPRESSION ET COPIE DES FILMS

-- Supprimer le film numéro 3
DELETE FROM films
WHERE id = 3;

-- Supprimer les films de catégorie Comedie
DELETE FROM films
WHERE genre = 'Comedie';

-- Compter les films restants
SELECT COUNT(*) AS total_films
FROM films;

-- Créer une copie de la table films
CREATE TABLE films_copie AS
SELECT * FROM films;

-- Mettre toutes les notes de la copie à zéro
UPDATE films_copie
SET note = 0;

-- Vérifier la copie
SELECT titre, note FROM films_copie;

-- Supprimer la table copie
DROP TABLE films_copie;


-- BONUS : RELATION ENTRE DEUX TABLES

-- Création de la table avis
CREATE TABLE avis (
    id INT AUTO_INCREMENT PRIMARY KEY,
    film_id INT NOT NULL,
    auteur VARCHAR(50) NOT NULL,
    commentaire TEXT,
    date_avis DATE,
    FOREIGN KEY (film_id) REFERENCES films(id)
);


-- BONUS 1 : INSERTION DES AVIS

-- Ajouter cinq avis sur trois films
INSERT INTO avis (film_id, auteur, commentaire, date_avis)
VALUES
(1, 'Asmaa', 'Un excellent film !', '2026-12-01'),
(1, 'Sara', 'Une histoire magnifique.', '2026-12-02'),
(2, 'Youssef', 'Des effets visuels incroyables.', '2026-12-03'),
(2, 'Lina', 'J ai beaucoup aime ce film.', '2026-12-04'),
(4, 'Adam', 'Un film tres intelligent.', '2026-12-05');

-- Afficher tous les avis
SELECT * FROM avis;


-- BONUS 2 : INNER JOIN

-- Afficher chaque avis avec le titre de son film
SELECT f.titre, a.auteur, a.commentaire
FROM avis AS a
INNER JOIN films AS f
ON a.film_id = f.id;


-- BONUS 3 : COUNT + GROUP BY + INNER JOIN

-- Compter les avis de chaque film ayant des avis
SELECT f.titre, COUNT(a.id) AS nombre_avis
FROM films AS f
INNER JOIN avis AS a
ON f.id = a.film_id
GROUP BY f.id, f.titre;


-- BONUS 4 : LEFT JOIN

-- Afficher tous les films, même ceux sans avis
-- COUNT(a.id) permet d'obtenir 0 pour un film sans avis
SELECT f.titre, COUNT(a.id) AS nombre_avis
FROM films AS f
LEFT JOIN avis AS a
ON f.id = a.film_id
GROUP BY f.id, f.titre;


-- BONUS 5 : TEST DE LA CLÉ ÉTRANGÈRE

-- Tester un avis avec un film inexistant
-- Cette requête doit provoquer ERROR 1452
INSERT INTO avis (film_id, auteur, commentaire, date_avis)
VALUES (999, 'Asmaa', 'Un très bon film !', '2026-12-06');


-- BONUS 6 : TEST DE SUPPRESSION

-- Supprimer un film qui possède des avis
-- Cette requête doit provoquer ERROR 1451
DELETE FROM films
WHERE id = 1;

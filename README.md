# HIBERNATE-TP3

=== Test de la suppression orpheline ===
Hibernate: 
    insert 
    into
        salles
        (id, capacite, description, nom) 
    values
        (default, ?, ?, ?)
Hibernate: 
    insert 
    into
        salles
        (id, capacite, description, nom) 
    values
        (default, ?, ?, ?)
Hibernate: 
    insert 
    into
        utilisateurs
        (id, email, nom, prenom) 
    values
        (default, ?, ?, ?)
Hibernate: 
    insert 
    into
        reservations
        (id, date_debut, date_fin, motif, salle_id, utilisateur_id) 
    values
        (default, ?, ?, ?, ?, ?)
Hibernate: 
    insert 
    into
        reservations
        (id, date_debut, date_fin, motif, salle_id, utilisateur_id) 
    values
        (default, ?, ?, ?, ?, ?)
Utilisateur avec deux réservations créé !
Nombre de réservations avant suppression : 2
Hibernate: 
    delete 
    from
        reservations 
    where
        id=?
Hibernate: 
    select
        utilisateu0_.id as id1_4_0_,
        utilisateu0_.email as email2_4_0_,
        utilisateu0_.nom as nom3_4_0_,
        utilisateu0_.prenom as prenom4_4_0_ 
    from
        utilisateurs utilisateu0_ 
    where
        utilisateu0_.id=?
Hibernate: 
    select
        reservatio0_.utilisateur_id as utilisat6_1_0_,
        reservatio0_.id as id1_1_0_,
        reservatio0_.id as id1_1_1_,
        reservatio0_.date_debut as date_deb2_1_1_,
        reservatio0_.date_fin as date_fin3_1_1_,
        reservatio0_.motif as motif4_1_1_,
        reservatio0_.salle_id as salle_id5_1_1_,
        reservatio0_.utilisateur_id as utilisat6_1_1_ 
    from
        reservations reservatio0_ 
    where
        reservatio0_.utilisateur_id=?
Nombre de réservations après suppression : 1
Hibernate: 
    select
        reservatio0_.id as id1_1_0_,
        reservatio0_.date_debut as date_deb2_1_0_,
        reservatio0_.date_fin as date_fin3_1_0_,
        reservatio0_.motif as motif4_1_0_,
        reservatio0_.salle_id as salle_id5_1_0_,
        reservatio0_.utilisateur_id as utilisat6_1_0_ 
    from
        reservations reservatio0_ 
    where
        reservatio0_.id=?
La réservation existe-t-elle encore ? false

=== Test de la relation ManyToMany avec Équipement ===
Hibernate: 
    insert 
    into
        salles
        (id, capacite, description, nom) 
    values
        (default, ?, ?, ?)
Hibernate: 
    insert 
    into
        equipements
        (id, description, nom) 
    values
        (default, ?, ?)
Hibernate: 
    insert 
    into
        equipements
        (id, description, nom) 
    values
        (default, ?, ?)
Hibernate: 
    insert 
    into
        salles
        (id, capacite, description, nom) 
    values
        (default, ?, ?, ?)
Hibernate: 
    insert 
    into
        equipements
        (id, description, nom) 
    values
        (default, ?, ?)
Hibernate: 
    insert 
    into
        salle_equipement
        (salle_id, equipement_id) 
    values
        (?, ?)
Hibernate: 
    insert 
    into
        salle_equipement
        (salle_id, equipement_id) 
    values
        (?, ?)
Hibernate: 
    insert 
    into
        salle_equipement
        (salle_id, equipement_id) 
    values
        (?, ?)
Hibernate: 
    insert 
    into
        salle_equipement
        (salle_id, equipement_id) 
    values
        (?, ?)
Salles et équipements créés avec succès !

Vérification des relations ManyToMany :
Hibernate: 
    select
        salle0_.id as id1_3_0_,
        salle0_.capacite as capacite2_3_0_,
        salle0_.description as descript3_3_0_,
        salle0_.nom as nom4_3_0_ 
    from
        salles salle0_ 
    where
        salle0_.id=?
Salle : Salle de réunion D104
Équipements :
Hibernate: 
    select
        equipement0_.salle_id as salle_id1_2_0_,
        equipement0_.equipement_id as equipeme2_2_0_,
        equipement1_.id as id1_0_1_,
        equipement1_.description as descript2_0_1_,
        equipement1_.nom as nom3_0_1_ 
    from
        salle_equipement equipement0_ 
    inner join
        equipements equipement1_ 
            on equipement0_.equipement_id=equipement1_.id 
    where
        equipement0_.salle_id=?
- Projecteur
- Système de visioconférence
Hibernate: 
    select
        salle0_.id as id1_3_0_,
        salle0_.capacite as capacite2_3_0_,
        salle0_.description as descript3_3_0_,
        salle0_.nom as nom4_3_0_ 
    from
        salles salle0_ 
    where
        salle0_.id=?

Salle : Salle de formation E205
Équipements :
Hibernate: 
    select
        equipement0_.salle_id as salle_id1_2_0_,
        equipement0_.equipement_id as equipeme2_2_0_,
        equipement1_.id as id1_0_1_,
        equipement1_.description as descript2_0_1_,
        equipement1_.nom as nom3_0_1_ 
    from
        salle_equipement equipement0_ 
    inner join
        equipements equipement1_ 
            on equipement0_.equipement_id=equipement1_.id 
    where
        equipement0_.salle_id=?
- Projecteur
- Écran interactif
Hibernate: 
    select
        equipement0_.id as id1_0_,
        equipement0_.description as descript2_0_,
        equipement0_.nom as nom3_0_ 
    from
        equipements equipement0_ 
    where
        equipement0_.nom=?

Équipement : Projecteur
Salles équipées :
Hibernate: 
    select
        salles0_.equipement_id as equipeme2_2_0_,
        salles0_.salle_id as salle_id1_2_0_,
        salle1_.id as id1_3_1_,
        salle1_.capacite as capacite2_3_1_,
        salle1_.description as descript3_3_1_,
        salle1_.nom as nom4_3_1_ 
    from
        salle_equipement salles0_ 
    inner join
        salles salle1_ 
            on salles0_.salle_id=salle1_.id 
    where
        salles0_.equipement_id=?
- Salle de formation E205
- Salle de réunion D104
Hibernate: 
    delete 
    from
        salle_equipement 
    where
        salle_id=? 
        and equipement_id=?
Hibernate: 
    select
        salle0_.id as id1_3_0_,
        salle0_.capacite as capacite2_3_0_,
        salle0_.description as descript3_3_0_,
        salle0_.nom as nom4_3_0_ 
    from
        salles salle0_ 
    where
        salle0_.id=?

Salle après suppression d'un équipement : Salle de réunion D104
Équipements restants :
Hibernate: 
    select
        equipement0_.salle_id as salle_id1_2_0_,
        equipement0_.equipement_id as equipeme2_2_0_,
        equipement1_.id as id1_0_1_,
        equipement1_.description as descript2_0_1_,
        equipement1_.nom as nom3_0_1_ 
    from
        salle_equipement equipement0_ 
    inner join
        equipements equipement1_ 
            on equipement0_.equipement_id=equipement1_.id 
    where
        equipement0_.salle_id=?
- Système de visioconférence
Hibernate: 
    select
        equipement0_.id as id1_0_0_,
        equipement0_.description as descript2_0_0_,
        equipement0_.nom as nom3_0_0_ 
    from
        equipements equipement0_ 
    where
        equipement0_.id=?

L'équipement existe-t-il encore ? true
Hibernate: 
    
    drop table if exists equipements CASCADE 
Hibernate: 
    
    drop table if exists reservations CASCADE 
Hibernate: 
    
    drop table if exists salle_equipement CASCADE 
Hibernate: 
    
    drop table if exists salles CASCADE 
Hibernate: 
    
    drop table if exists utilisateurs CASCADE 

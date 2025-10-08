%% Diagramme de Cas d'Utilisation pour le Site Web Restaurant BIDZI
flowchart TD
    %% Acteurs
    Client[Client\n(inscrit)] ---|"S'inscrire"| Sinscrire
    Client ---|"Se connecter"| SeConnecter
    Client ---|"Consulter le menu"| ConsulterMenu
    Client ---|"Ajouter un plat au panier"| AjouterPlatAuPanier
    Client ---|"Modifier le panier"| ModifierPanier
    Client ---|"Valider la commande"| ValiderCommande
    Client ---|"Choisir livraison/retrait"| ChoisirLivraisonRetrait
    Client ---|"Choisir le mode de paiement"| ChoisirModePaiement
    Client ---|"Payer la commande"| PayerCommande
    Client ---|"Consulter l'historique des commandes"| ConsulterHistorique

    Administrateur[Administrateur] ---|"Gérer le catalogue des plats"| GérerCatalogue
    Administrateur ---|"Consulter et mettre à jour les commandes"| ConsulterMiseÀJourCommandes
    Administrateur ---|"Gérer les clients"| GérerClients
    Administrateur ---|"Consulter les statistiques de vente"| ConsulterStatistiques

    Visiteur[Visiteur\n(non inscrit)] ---|"Consulter le menu"| ConsulterMenu
    Visiteur ---|"Consulter les informations du restaurant"| ConsulterInfos

    %% Regroupement
    subgraph Site Web Restaurant BIDZI
        Sinscrire --> SeConnecter
        SeConnecter --> ConsulterMenu
        ConsulterMenu --> AjouterPlatAuPanier
        AjouterPlatAuPanier --> ModifierPanier
        ModifierPanier --> ValiderCommande
        ValiderCommande --> ChoisirLivraisonRetrait
        ChoisirLivraisonRetrait --> ChoisirModePaiement
        ChoisirModePaiement --> PayerCommande
        PayerCommande --> ConsulterHistorique

        GérerCatalogue --> ConsulterMiseÀJourCommandes
        ConsulterMiseÀJourCommandes --> GérerClients
        GérerClients --> ConsulterStatistiques
    end
%% Diagramme de Classes pour le Site Web Restaurant BIDZI
classDiagram
    %% Classes
    class Client {
        -idClient: int
        -nom: String
        -prénom: String
        -email: String
        -téléphone: String
        -motDePasse: String
        -adresse: String
        -dateInscription: Date
        +sInscrire()
        +seConnecter()
        +consulterMenu()
        +consulterHistoriqueCommandes()
    }

    class Plat {
        -idPlat: int
        -nom: String
        -description: String
        -prix: double
        -disponible: boolean
        +mettreÀJourDisponibilité()
        +afficherDétails()
    }

    class Catégorie {
        -idCatégorie: int
        -nom: String
        +ajouterPlat(Plat)
        +listerPlats()
    }

    class Panier {
        -idPanier: int
        -dateCréation: Date
        -listePlats: List~Plat~
        -total: double
        +ajouterPlat(Plat, quantité)
        +supprimerPlat(Plat)
        +calculerTotal()
    }

    class Commande {
        -idCommande: int
        -date: Date
        -statut: String
        -modeLivraison: String
        -modePaiement: String
        -total: double
        +validerCommande()
        +mettreÀJourStatut(String)
        +calculerTotal()
    }

    class Paiement {
        -idPaiement: int
        -montant: double
        -date: Date
        -statut: String
        -modePaiement: String
        +validerPaiement()
        +annulerPaiement()
    }

    class Administrateur {
        -idAdmin: int
        -nom: String
        -email: String
        -motDePasse: String
        +ajouterPlat(Plat)
        +mettreÀJourPlat(Plat)
        +supprimerPlat(Plat)
        +consulterCommandes()
        +générerStatistiques()
    }

    %% Relations
    Client "1" --> "n" Commande: passe
    Commande "n" --> "m" Plat: contient
    Commande "1" --> "1" Paiement: a
    Plat "n" --> "1" Catégorie: appartient à
    Client "1" --> "1" Panier: possède
    Panier "n" --> "m" Plat: contient

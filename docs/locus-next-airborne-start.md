# Départ en vol — 1.6.1

Les scénarios de formatVersion 2 peuvent définir configuration.airborneStart (latitude, longitude). Ils démarrent à ce point, à la vitesse de croisière, puis suivent airWaypoints, descente, approche, atterrissage et roulage. Les étapes au sol avant vol et groundOnly sont incompatibles. Les six points historiques restent requis pour la compatibilité du modèle, mais les étapes de départ ne sont pas exécutées.

Les imports de format 1 conservent leur comportement ; un départ en vol exige le format 2, rejeté par les anciennes versions. La hauteur de croisière est limitée par la distance de descente. La trajectoire aérienne reste simulée et l’altitude affichée, non injectée.

Tests : première position et vitesse en croisière, absence de décollage, continuité vers l’atterrissage, fin de roulage, sérialisation et rejet des combinaisons invalides. Validation iPhone requise.

---
title: "README.md"
format: html
editor: visual
---

# Analyse climat et catastrophes

Ce projet explore les liens entre les anomalies climatiques et les impacts des catastrophes naturelles en France, à partir de données météorologiques (stations SYNOP) et d’événements extrêmes (base EM-DAT).

## 🎯 Objectif

-   Analyser les écarts de température mensuels par rapport à la moyenne historique
-   Étudier la fréquence et la gravité des catastrophes naturelles (nombre, décès, dommages)
-   Explorer les corrélations entre climat et impacts humains

## 🗃️ Données utilisées

-   **Météo** : données horaires des stations SYNOP, agrégées par mois
-   **Catastrophes** : base EM-DAT (événements en France)

## 🛠️ Outils

-   **Langage** : R
-   **Packages** : `data.table`, `ggplot2`, `lubridate`, `openxlsx`
-   **Environnement** : RStudio + Quarto
-   **Hébergement** : GitHub Pages

## 🤖 Intelligence artificielle

L’intelligence artificielle (**Copilot**) a été utilisée pour :

-   Expliquer le code R
-   Structurer le site Quarto et guider sa mise en ligne

⚠️ Tous les calculs, agrégations et graphiques ont été réalisés exclusivement avec **R**.

## 🔁 Reproduire le projet

1.  Cloner ce dépôt :

    ``` bash
    git clone https://github.com/BAKOUNA/Analyse-climat-catastrophes.git
    cd Analyse-climat-catastrophes
    ```

2.  Ouvrir dans **RStudio**

3.  Installer les packages nécessaires :

    ```{r}
    install.packages(c("data.table", "ggplot2", "lubridate", "openxlsx"))
    ```

4.  Rendre le site :

    ```{r}
    quarto::quarto_render()
    ```

5.  Ouvrir le site dans un navigateur ou publier avec GitHub Pages

## 🌐 Site en ligne

Accédez au site ici :\
👉 <https://bakouna.github.io/Analyse-climat-catastrophes/>

## 👤 Auteur

Projet réalisé par **Jaldi Lebrun BAKOUNA**\
Formation : M2 I3E\
Année : 2025 - 2026

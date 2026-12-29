# Libellés à corriger dans le fichier INSEE des communes d'outre-mer depuis 1943

Le fichier [`v_commune_outremer_depuis_1943.csv`](https://www.insee.fr/fr/information/8740222) (Code officiel géographique 2026) écrit mal le nom de 15 communes : 8 en Algérie, 5 au Maroc et 2 en Tunisie. Les éditions imprimées du Code officiel géographique donnent les bons noms.

Ces écarts empêchent des personnes nées dans ces communes de retrouver leur lieu de naissance dans les formulaires qui utilisent ce fichier. Une personne née à Rouïba, par exemple, n'y trouve que « Roubaïa ».

- [Version mise en page](https://greybird.github.io/cog-outremer-corrections/)
- [Corrections au format CSV](corrections.csv)

## Corrections proposées

| Code | Fichier actuel | Imprimé | Pays |
|---|---|---|---|
| 91116 | Attabta | **Attatba** | Algérie |
| 91140 | Douadoua | **Douaouda** | Algérie |
| 91169 | Roubaïa | **Rouïba** | Algérie |
| 91176 | Souna | **Souma** | Algérie |
| 91313 | Bou-Mefda | **Bou-Medfa** | Algérie |
| 91416 | Oued-Fouda | **Oued-Fodda** | Algérie |
| 92141 | Rio-Salade | **Rio-Salado** | Algérie |
| 92330 | Tonin | **Tounin** | Algérie |
| 95264 | Tahaïa | **Tahala** | Maroc |
| 95372 | Sjoura-des-Ahl-el-Ouste | **Skoura-des-Ahl-el-Oust** | Maroc |
| 95381 | Boumaine-du-Dadès | **Boumalne-du-Dadès** | Maroc |
| 95693 | Had-Koourt | **Had-Kourt** | Maroc |
| 95743 | Irhem | **Irherm** | Maroc |
| 96315 | Kalla-Djerda | **Kalaa-Djerda** | Tunisie |
| 96316 | Kalla-Es-Senan | **Kalaa-Senan** | Tunisie |

## Preuves

Chaque extrait montre la ligne de la commune et ses voisines. « Vue » désigne la page du PDF.

### 91116 : ~~Attabta~~ → **Attatba**

Fichier INSEE : `"COM","91116","0","ATTABTA","Attabta","Attabta","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91116-1.jpg" width="400" alt="91116, Première édition, vue 4"></a><br>Première édition, vue 4</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91116-2.jpg" width="400" alt="91116, Première édition, vue 18"></a><br>Première édition, vue 18</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91116-3.jpg" width="400" alt="91116, Édition 1960, vue 11"></a><br>Édition 1960, vue 11</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91116-4.jpg" width="400" alt="91116, Édition 1960, vue 38"></a><br>Édition 1960, vue 38</td></tr>
</table>

### 91140 : ~~Douadoua~~ → **Douaouda**

Fichier INSEE : `"COM","91140","0","DOUADOUA","Douadoua","Douadoua","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91140-1.jpg" width="400" alt="91140, Première édition, vue 4"></a><br>Première édition, vue 4</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91140-2.jpg" width="400" alt="91140, Première édition, vue 18"></a><br>Première édition, vue 18</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91140-3.jpg" width="400" alt="91140, Édition 1960, vue 11"></a><br>Édition 1960, vue 11</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91140-4.jpg" width="400" alt="91140, Édition 1960, vue 41"></a><br>Édition 1960, vue 41</td></tr>
</table>

### 91169 : ~~Roubaïa~~ → **Rouïba**

Fichier INSEE : `"COM","91169","0","ROUBAIA","Roubaïa","Roubaïa","1943-01-01","1962-07-05"`

La première édition imprime « Rouiba » dans une table et « Rouïba » dans l’autre. Seul le tréma varie.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91169-1.jpg" width="400" alt="91169, Première édition, vue 5"></a><br>Première édition, vue 5</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91169-2.jpg" width="400" alt="91169, Première édition, vue 18"></a><br>Première édition, vue 18</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91169-3.jpg" width="400" alt="91169, Édition 1960, vue 12"></a><br>Édition 1960, vue 12</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91169-4.jpg" width="400" alt="91169, Édition 1960, vue 49"></a><br>Édition 1960, vue 49</td></tr>
</table>

### 91176 : ~~Souna~~ → **Souma**

Fichier INSEE : `"COM","91176","0","SOUNA","Souna","Souna","1943-01-01","1962-07-05"`

La coquille est déjà dans une des deux tables de la première édition (« Souna ») : c’est sans doute l’origine de l’erreur. L’autre table et l’édition 1960 donnent « Souma ».

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91176-1.jpg" width="400" alt="91176, Première édition, vue 5"></a><br>Première édition, vue 5</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91176-2.jpg" width="400" alt="91176, Première édition, vue 18"></a><br>Première édition, vue 18</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91176-3.jpg" width="400" alt="91176, Édition 1960, vue 12"></a><br>Édition 1960, vue 12</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91176-4.jpg" width="400" alt="91176, Édition 1960, vue 50"></a><br>Édition 1960, vue 50</td></tr>
</table>

### 91313 : ~~Bou-Mefda~~ → **Bou-Medfa**

Fichier INSEE : `"COM","91313","0","BOU MEFDA","Bou-Mefda","Bou-Mefda","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91313-1.jpg" width="400" alt="91313, Première édition, vue 4"></a><br>Première édition, vue 4</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91313-2.jpg" width="400" alt="91313, Première édition, vue 19"></a><br>Première édition, vue 19</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91313-3.jpg" width="400" alt="91313, Édition 1960, vue 25"></a><br>Édition 1960, vue 25</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91313-4.jpg" width="400" alt="91313, Édition 1960, vue 40"></a><br>Édition 1960, vue 40</td></tr>
</table>

### 91416 : ~~Oued-Fouda~~ → **Oued-Fodda**

Fichier INSEE : `"COM","91416","0","OUED FOUDA","Oued-Fouda","Oued-Fouda","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91416-1.jpg" width="400" alt="91416, Première édition, vue 5"></a><br>Première édition, vue 5</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/91416-2.jpg" width="400" alt="91416, Première édition, vue 19"></a><br>Première édition, vue 19</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91416-3.jpg" width="400" alt="91416, Édition 1960, vue 25"></a><br>Édition 1960, vue 25</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/91416-4.jpg" width="400" alt="91416, Édition 1960, vue 47"></a><br>Édition 1960, vue 47</td></tr>
</table>

### 92141 : ~~Rio-Salade~~ → **Rio-Salado**

Fichier INSEE : `"COM","92141","0","RIO SALADE","Rio-Salade","Rio-Salade","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92141-1.jpg" width="400" alt="92141, Première édition, vue 9"></a><br>Première édition, vue 9</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92141-2.jpg" width="400" alt="92141, Première édition, vue 21"></a><br>Première édition, vue 21</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92141-3.jpg" width="400" alt="92141, Édition 1960, vue 23"></a><br>Édition 1960, vue 23</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92141-4.jpg" width="400" alt="92141, Édition 1960, vue 49"></a><br>Édition 1960, vue 49</td></tr>
</table>

### 92330 : ~~Tonin~~ → **Tounin**

Fichier INSEE : `"COM","92330","0","TONIN","Tonin","Tonin","1943-01-01","1962-07-05"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92330-1.jpg" width="400" alt="92330, Première édition, vue 9"></a><br>Première édition, vue 9</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92330-2.jpg" width="400" alt="92330, Première édition, vue 22"></a><br>Première édition, vue 22</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92330-3.jpg" width="400" alt="92330, Édition 1960, vue 22"></a><br>Édition 1960, vue 22</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92330-4.jpg" width="400" alt="92330, Édition 1960, vue 51"></a><br>Édition 1960, vue 51</td></tr>
</table>

### 95264 : ~~Tahaïa~~ → **Tahala**

Fichier INSEE : `"COM","95264","0","TAHAIA","Tahaïa","Tahaïa","1943-01-01","1956-03-02"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95264-1.jpg" width="400" alt="95264, Première édition, vue 29"></a><br>Première édition, vue 29</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95264-2.jpg" width="400" alt="95264, Première édition, vue 41"></a><br>Première édition, vue 41</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95264-3.jpg" width="400" alt="95264, Annexe Maroc, vue 8"></a><br>Annexe Maroc, vue 8</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95264-4.jpg" width="400" alt="95264, Annexe Maroc, vue 25"></a><br>Annexe Maroc, vue 25</td></tr>
</table>

### 95372 : ~~Sjoura-des-Ahl-el-Ouste~~ → **Skoura-des-Ahl-el-Oust**

Fichier INSEE : `"COM","95372","0","SJOURA DES AHL EL OUSTE","Sjoura-des-Ahl-el-Ouste","Sjoura-des-Ahl-el-Ouste","1943-01-01","1956-03-02"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95372-1.jpg" width="400" alt="95372, Première édition, vue 30"></a><br>Première édition, vue 30</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95372-2.jpg" width="400" alt="95372, Première édition, vue 41"></a><br>Première édition, vue 41</td></tr>
</table>

### 95381 : ~~Boumaine-du-Dadès~~ → **Boumalne-du-Dadès**

Fichier INSEE : `"COM","95381","0","BOUMAINE DU DADES","Boumaine-du-Dadès","Boumaine-du-Dadès","1943-01-01","1956-03-02"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95381-1.jpg" width="400" alt="95381, Première édition, vue 30"></a><br>Première édition, vue 30</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95381-2.jpg" width="400" alt="95381, Première édition, vue 38"></a><br>Première édition, vue 38</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95381-3.jpg" width="400" alt="95381, Annexe Maroc, vue 10"></a><br>Annexe Maroc, vue 10</td></tr>
</table>

### 95693 : ~~Had-Koourt~~ → **Had-Kourt**

Fichier INSEE : `"COM","95693","0","HAD KOOURT","Had-Koourt","Had-Koourt","1943-01-01","1956-03-02"`

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95693-1.jpg" width="400" alt="95693, Première édition, vue 34"></a><br>Première édition, vue 34</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95693-2.jpg" width="400" alt="95693, Première édition, vue 39"></a><br>Première édition, vue 39</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95693-3.jpg" width="400" alt="95693, Annexe Maroc, vue 15"></a><br>Annexe Maroc, vue 15</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95693-4.jpg" width="400" alt="95693, Annexe Maroc, vue 21"></a><br>Annexe Maroc, vue 21</td></tr>
</table>

### 95743 : ~~Irhem~~ → **Irherm**

Fichier INSEE : `"COM","95743","0","IRHEM","Irhem","Irhem","1943-01-01","1956-03-02"`

Une des deux tables de la première édition imprime « Irhem ». L’autre table et les deux de l’annexe Maroc donnent « Irherm ».

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95743-1.jpg" width="400" alt="95743, Première édition, vue 35"></a><br>Première édition, vue 35</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95743-2.jpg" width="400" alt="95743, Première édition, vue 39"></a><br>Première édition, vue 39</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95743-3.jpg" width="400" alt="95743, Annexe Maroc, vue 16"></a><br>Annexe Maroc, vue 16</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881"><img src="scans/95743-4.jpg" width="400" alt="95743, Annexe Maroc, vue 21"></a><br>Annexe Maroc, vue 21</td></tr>
</table>

### 96315 : ~~Kalla-Djerda~~ → **Kalaa-Djerda**

Fichier INSEE : `"COM","96315","0","KALLA DJERDA","Kalla-Djerda","Kalla-Djerda","1943-01-01","1956-03-20"`

Le fichier écrit bien « Kalaa » pour la commune voisine 96428 Kalaa-Kébira.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96315-1.jpg" width="400" alt="96315, Première édition, vue 46"></a><br>Première édition, vue 46</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96315-2.jpg" width="400" alt="96315, Première édition, vue 52"></a><br>Première édition, vue 52</td></tr>
</table>

### 96316 : ~~Kalla-Es-Senan~~ → **Kalaa-Senan**

Fichier INSEE : `"COM","96316","0","KALLA ES SENAN","Kalla-Es-Senan","Kalla-Es-Senan","1943-01-01","1956-03-20"`

Même erreur « Kalla ». Les tables imprimées n’ont pas non plus le « Es ».

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96316-1.jpg" width="400" alt="96316, Première édition, vue 46"></a><br>Première édition, vue 46</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96316-2.jpg" width="400" alt="96316, Première édition, vue 52"></a><br>Première édition, vue 52</td></tr>
</table>

## À trancher par l'INSEE

Ces 7 écarts sont réels, mais les sources ne suffisent pas à désigner la bonne forme.

### 92422 : Prudon (imprimé : Prudhon / Prudon)

Fichier INSEE : `"COM","92422","0","PRUDON","Prudon","Prudon","1943-01-01","1962-07-05"`

Le fichier suit l’édition 1960.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92422-1.jpg" width="400" alt="92422, Première édition, vue 9"></a><br>Première édition, vue 9</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92422-2.jpg" width="400" alt="92422, Première édition, vue 22"></a><br>Première édition, vue 22</td></tr>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92422-3.jpg" width="400" alt="92422, Édition 1960, vue 23"></a><br>Édition 1960, vue 23</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92422-4.jpg" width="400" alt="92422, Édition 1960, vue 48"></a><br>Édition 1960, vue 48</td></tr>
</table>

### 92113 : Aïn-Kial (imprimé : Aïn-Kial / Aïn-Khial)

Fichier INSEE : `"COM","92113","0","AIN KIAL","Aïn-Kial","Aïn-Kial","1943-01-01","1962-07-05"`

Le fichier suit la première édition.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/92113-1.jpg" width="400" alt="92113, Première édition, vue 8"></a><br>Première édition, vue 8</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/92113-2.jpg" width="400" alt="92113, Édition 1960, vue 23"></a><br>Édition 1960, vue 23</td></tr>
</table>

### 93120 : Guettar-el-Aïech (imprimé : Guettar-El-Aïech / Guettar-El-Aïch)

Fichier INSEE : `"COM","93120","0","GUETTAR EL AIECH","Guettar-el-Aïech","Guettar-el-Aïech","1943-01-01","1962-07-05"`

Le fichier suit la première édition.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/93120-1.jpg" width="400" alt="93120, Première édition, vue 23"></a><br>Première édition, vue 23</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/93120-2.jpg" width="400" alt="93120, Édition 1960, vue 18"></a><br>Édition 1960, vue 18</td></tr>
</table>

### 93412 : Chefka (imprimé : Chefka / Chekfa)

Fichier INSEE : `"COM","93412","0","CHEFKA","Chefka","Chefka","1943-01-01","1962-07-05"`

Le fichier suit la première édition.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/93412-1.jpg" width="400" alt="93412, Première édition, vue 12"></a><br>Première édition, vue 12</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/93412-2.jpg" width="400" alt="93412, Édition 1960, vue 17"></a><br>Édition 1960, vue 17</td></tr>
</table>

### 93513 : Guelaât-Bou-Sba (imprimé : Guelaât-Bou-Sba / Guelaa-Bou-Sba)

Fichier INSEE : `"COM","93513","0","GUELAAT BOU SBA","Guelaât-Bou-Sba","Guelaât-Bou-Sba","1943-01-01","1962-07-05"`

Le fichier suit la première édition.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/93513-1.jpg" width="400" alt="93513, Première édition, vue 12"></a><br>Première édition, vue 12</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d"><img src="scans/93513-2.jpg" width="400" alt="93513, Édition 1960, vue 15"></a><br>Édition 1960, vue 15</td></tr>
</table>

### 96426 : Sidi-Ali-Nar’s-Allah (imprimé : Sidi-Ali-Marrallah)

Fichier INSEE : `"COM","96426","0","SIDI ALI NAR S ALLAH","Sidi-Ali-Nar’s-Allah","Sidi-Ali-Nar’s-Allah","1943-01-01","1956-03-20"`

Le libellé du fichier (« Nar’s-Allah ») et celui de l’imprimé paraissent tous deux altérés.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96426-1.jpg" width="400" alt="96426, Première édition, vue 47"></a><br>Première édition, vue 47</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/96426-2.jpg" width="400" alt="96426, Première édition, vue 54"></a><br>Première édition, vue 54</td></tr>
</table>

### 95479 : Tinejdad (imprimé : Tinejdad)

Fichier INSEE : `"COM","95479","0","TINEJDAD","Tinejdad","Tinejdad","1943-01-01","1956-03-02"`

Le nom est correct, mais l’imprimé lui donne le code 95477.

<table>
<tr><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95479-1.jpg" width="400" alt="95479, Première édition, vue 32"></a><br>Première édition, vue 32</td><td><a href="https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839"><img src="scans/95479-2.jpg" width="400" alt="95479, Première édition, vue 42"></a><br>Première édition, vue 42</td></tr>
</table>

## Sources et limites

- **Première édition** : [Algérie et territoires du Sud-algérien, code officiel géographique, 2e partie](https://www.bnsp.insee.fr/ark:/12148/bc6p08bn839), cataloguée 1943. Le document contient aussi le Maroc et la Tunisie.
- **Édition 1960** : [Code officiel géographique des communes d'Algérie](https://www.bnsp.insee.fr/ark:/12148/bc6p07b6f4d), établi au 1er janvier 1960. Les codes y sont différents, la comparaison se fait donc par le nom.
- **Annexe Maroc** : [Code officiel géographique, annexe n° 3](https://www.bnsp.insee.fr/ark:/12148/bc6p08bn881), cataloguée 1942.

Les 433 codes d'Algérie, 151 du Maroc et 114 de Tunisie ont été comparés à partir du texte reconnu automatiquement, puis chaque écart présenté ici a été relu sur le scan.

Neuf codes de Tunisie sont absents de l'imprimé et n'ont pas pu être vérifiés ainsi : 96144, 96221, 96228, 96229, 96429, 96457, 96458, 96467 et 96816. Les différences d'accents et de tirets n'ont pas été relevées.

Les scans viennent de la Bibliothèque numérique de la statistique publique (Insee, BnF).

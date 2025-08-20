<script setup>
import { ref, nextTick } from 'vue'
import skillsData from '../assets/skillsData.json'

const skills = skillsData.skills
const selectedSkill = ref(null)

const colorDev = ref('#E3371E')
const colorOpt = ref('#FF7A48')
const colorAdm = ref('#ddb31b')
const colorGer = ref('#138F46')
const colorPro = ref('#0593A2')
const colorEqu = ref('#103778')

const colorDevIn = ref('#ffbbbb')
const colorOptIn = ref('#FEBEB0')
const colorAdmIn = ref('#ebd480')
const colorGerIn = ref('#49DC86')
const colorProIn = ref('#96d4db')
const colorEquIn = ref('#7b8fb3')

const toggleSkill = (skill) => {
  selectedSkill.value = selectedSkill.value === skill ? null : skill
}
</script>

<template>
  <div class="flex flex-col justify-center items-center mb-12 pt-48 mx-96">
    <h1 class="text-6xl mb-12 max-sm:text-5xl font-extralight tracking-in-expand">Compétences</h1>
    <p>J'ai effectué ma troisième année au BUT informatique en alternance chez Divy. Durant cette année, j’ai eu l’occasion de travailler sur des projets variés dans mon entreprise d'accueil mais aussi à l'IUT au travers des SAE.
Ces missions m’ont permis de consolider mes compétences acquises en BUT, mais aussi de développer de nouvelles pratiques, en particulier en gestion de projet et en relation client.
Je présente ici mon bilan personnel, organisé autour des compétences du référentiel BUT Informatique.</p>
  </div>

  <div class="competencesDiv">
    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'dev' }"
      @click="toggleSkill('dev')"
    >
      <div :style="{ '--color': colorDev }" class="chevron h-24">
        <h2><span style="font-weight: 700">Réaliser</span> un développement d'application</h2>
      </div>
      <div :style="{ '--color': colorDevIn }" class="chevron" v-if="selectedSkill === 'dev'">
        <p>Je suis capable de développer et maintenir des applications adaptées aux besoins des utilisateurs</p>

        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>J’ai développé et maintenu plusieurs applications professionnelles adaptées aux besoins des clients.</p>
        <ul>
          <li><span class="font-medium">- Développement sur trois supports</span> : CRM Divalto Weavy (web, extranet, mobile).</li>
          <li><span class="font-medium">- Personnalisation d’applications complexes</span> pour répondre aux besoins spécifiques.</li>
          <li><span class="font-medium">- Correction de bugs et maintenance</span> en production.</li>
        </ul>
        <br></br>
        <div class="flex flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/ExtranetAT.png" />
          <p>Csréation d’un extranet pour permettre aux clients de suivre leurs tickets d’assistance.</p>
        </div>
        <br></br>

        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          En parallèle, j’ai travaillé sur un ERP pédagogique. Au premier semestre, nous avons conçu et développé
          un ERP complet, puis au second semestre nous avons repris et amélioré l’ERP d’une autre classe.
        </p>
        <ul>
          <li>- Choix d’une structure de données adaptée pour stocker tickets et documents.</li>
          <li>- Amélioration de l’application après phase de recette.</li>
          <li>- Évolution et maintien en conditions opérationnelles.</li>
        </ul>
        <br></br>

        <p><span class="font-semibold">Projets personnels</span></p>
        <div class="flex flex-row max-sm:flex-col justify-center items-center">
          <p>
            J’ai développé un jeu de type “clicker” en Java durant ma première année de BUT, ce qui m’a permis
            de mettre en pratique mes connaissances en programmation orientée objet.
          </p>
          <img class="h-96 max-sm:h-48" src="../assets/images/EcoClicker.png" />
        </div>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Approfondir mes compétences ERP, car je n'ai pas eu l'occasion de beaucoup développer sur cet outil chez Divy.</li>
        </ul>
        <br></br>

      </div>
      <div :style="{ '--color': colorDev }" class="chevron h-6"></div>
    </div>

    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'opt' }"
      @click="toggleSkill('opt')"
    >
      <div :style="{ '--color': colorOpt }" class="chevron h-24">
        <h2><span style="font-weight: 700">Optimiser</span> des applications informatiques</h2>
      </div>
      <div :style="{ '--color': colorOptIn }" class="chevron h-auto" v-if="selectedSkill === 'opt'">
        <p>Je suis capable d’analyser un problème,et d'améliorer des programmes en fonction de critères spécifiques.</p>

        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>
          Au cours de mon alternance, j’ai été amené à analyser et améliorer des programmes existants. L’application sur laquelle je travaillais reposait sur un système de surcharge des fichiers, ce qui m’a conduit à relire et adapter du code déjà développé pour en optimiser certaines parties. J’ai également amélioré plusieurs requêtes SQL afin de réduire les temps de traitement et d’attente.
        </p>
        <p><span class="font-medium">Exemple :</span>correction d’un script de lecture des articles avec une douchette, qui prenait trop de temps à scanner et enregistrer les articles.
        </p>
        <br></br>



        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          À l’IUT, j’ai appris à utiliser et formaliser des outils mathématiques appliqués à l’informatique, comme les graphes. Par exemple, j’ai développé une application d’aide à la décision en optimisant les algorithmes utilisés, notamment l’algorithme de Dijkstra.
        </p>
        <div class="flex flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/SaeGraphe.png" />
          <p>
            Application d'aide à la décision réalisé en java durant la première année du BUT
            informatique
          </p>
        </div>
        <br></br>


        <p><span class="font-semibold">Projets personnels</span></p>
        <div class="flex flex-row max-sm:flex-col justify-center items-center">
          <p>
            En dehors de l'IUT, j'ai pu retravailler certains projets, en améliorant la structure des mes classes et en optimisant les algorithmes. Ces exercices m'ont permis de progresser dans ma capacité à anticiper la complexité d'un algorithme.
          </p>
        </div>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Je souhaite renforcer mes compétences en optimisation sur des projets de grande envergure, où la gestion des ressources est critique.</li>
        </ul>
        <br></br>

      </div>
      <div :style="{ '--color': colorOpt }" class="chevron h-6"></div>
    </div>

    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'equ' }"
      @click="toggleSkill('equ')"
    >
      <div :style="{ '--color': colorEqu }" class="chevron h-24">
        <h2><span style="font-weight: 700">Collaborer</span> dans une équipe informatique</h2>
      </div>
      <div :style="{ '--color': colorEquIn }" class="chevron h-auto" v-if="selectedSkill === 'equ'">
        <p>Je suis capable de manager une équipe et communiquer avec ses membres.</p>

        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>
          La collaboration a été essentielle tout au long de mon alternance. J’ai été amené à interagir
          directement avec les clients, notamment lors de réunions sur site pour analyser leurs besoins, mais
          également en répondant aux tickets d’assistance. Au sein de l’entreprise, j’ai travaillé avec des noninformaticiens, tels que le service commercial et le support, pour développer et améliorer le CRM interne
          (extranet AT, CRM interne, …). J’ai également collaboré avec d’autres développeurs et le chef de projet
          pour analyser la faisabilité de projets mêlant ERP et CRM, installer et former les collègues à GIT et suivre
          les évolutions techniques. De plus, j’ai participé aux journées d’entreprise et moments conviviaux
          renforçant la cohésion d’équipe, ce climat positif m’a aidé à mieux collaborer et à m’intégrer. Ces
          expériences m’ont permis de mieux anticiper les besoins et de communiquer efficacement avec
          différents acteurs.
        </p>
        <br></br>

        
        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          J'ai participé à deux projets importants : un casino en ligne et un ERP pédagogique. Ces projets ont été réalisé en méthode AGILE et avec un gros effectif (18 développeurs pour l'ERP). Nous avons utilisé différents outils de gestion de projet (GIT, Trello, ...)
        </p>
        <div class="flex flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/Crazyno.png" />
          <p class="text-center">
            Page d’accueil d'un casino en ligne. Il a été développé en équipe en méthode AGILE
            durant la deuxième année de mon BUT informatique. C'est un des plus gros projets que
            j'ai réalisés, il fallait réfléchir au sujet, le prévoir et conceptualiser l'application
            et sa base de données. Nous devions ensuite collaborer au sein de l'équipe, se répartir
            les différentes tâches et faire face aux difficultés rencontrées.
          </p>
          <br></br>

          <img class="h-96 max-sm:h-48" src="../assets/images/ERPpedagogique.png" />
          <p class="text-center">
            Page de calcul de semestre de l'ERP. Développé durant la troisième année de mon BUT. Il a fallu organiser une grosse équipe et gérer l'ensemble du projet sur un semestre. Nous avons ensuite récupéré le projet d'une autre classe pour l'améliorer.
          </p>
        </div>
        <br></br>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Je souhaite continuer à améliorer mes compétences de gestion de projet en général.</li>
        </ul>
        <br></br>

      </div>
      <div :style="{ '--color': colorEqu }" class="chevron h-6"></div>
    </div>

    <br></br>

    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'adm' }"
      @click="toggleSkill('adm')"
    >
      <div :style="{ '--color': colorAdm }" class="chevron h-24">
        <h2>
          <span style="font-weight: 700">Administrer</span> des systèmes communicants complexes
        </h2>
      </div>
      <div :style="{ '--color': colorAdmIn }" class="chevron h-auto" v-if="selectedSkill === 'adm'">
        <p>
          Je suis capable d’installer, de configurer, de maintenir en conditions opérationnelles des
          services et des réseaux. Je peux également optimiser le service informatique d’une
          organisation.
        </p>

        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>
          Pendant mon alternance, , j’ai participé à la création d’API permettant la communication entre ERP et CRM, ainsi qu’avec les API des clients. J’ai également géré les imports et exports de données ainsi que l’interfaçage entre les différents systèmes (mappage des données).
        </p>
        <p><span class="font-medium">Exemple :</span> API de récupération des factures présentent sur l'ERP, API permettant l'intégration des commandes d'un client dans l'ERP. </p>
        <br></br>

        
        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          À l’IUT, j’ai développé plusieurs API, notamment dans le cadre de l’ERP pédagogique conçu cette année. La conception d’applications communicantes et la sécurisation des services et données font également partie de mes compétences. J’ai appris et appliqué différentes techniques de chiffrement et de hachage pour protéger les informations sensibles. Nous avons aussi utilisé des outils comme Ansible et Docker pour automatiser et déployer certains services.
        </p>
        <div class="flex flex-row max-sm:flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/SAEIntroSysteme.png" />
          <p>
            Projet de configuration d'une machine virtuelle et installation des outils de
            développement.
          </p>
        </div>
        <br></br>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Je souhaite approfondir mes compétences en administration réseau et en
          conteneurisation. Nous avons appris à utiliser Docker et Ansible cette année, mais il me
          reste encore beaucoup à découvrir pour maîtriser pleinement ces outils.</li>
        </ul>
        <br></br>

      </div>
      <div :style="{ '--color': colorAdm }" class="chevron h-6"></div>
    </div>

    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'ger' }"
      @click="toggleSkill('ger')"
    >
      <div :style="{ '--color': colorGer }" class="chevron h-24">
        <h2><span style="font-weight: 700">Gérer</span> des données de l'information</h2>
      </div>
      <div :style="{ '--color': colorGerIn }" class="chevron h-auto" v-if="selectedSkill === 'ger'">
        <p>Je suis capable de gérer, d'exploiter et d'optimiser une base de données.</p>

        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>
          Cette année, j’ai pu travailler sur l’optimisation et l’interaction avec des bases de données, en créant
          des index, des tables, des champs et en réalisant et optimisant des requêtes SQL complexes. J’ai
          également développé des fonctionnalités de reporting et de statistiques, exploitant
          les données pour aider à la prise de décision.
        </p>
        <br></br>

        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          À l’IUT, j’ai travaillé sur plusieurs projets intégrant des bases de données. L’un d’entre eux consistait à développer une application web collaborative en Symfony. Nous avons conçu le modèle de données, écrit des requêtes SQL complexes et mis en place des fonctionnalités d’administration. J’ai également utilisé Power BI pour représenter et analyser les données.
        </p>
        <div class="flex flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/Crazymarket.png" />
          <p>Site web de gestion de liste de courses collaboratives réalisé en Symfony</p>
        </div>
        <br></br>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Je n'ai pas eu l'occasion de travailler sur la sécurisation des données, j'aimerais approfondir ce point.</li>
        </ul>
        <br></br>

      </div>
      <div :style="{ '--color': colorGer }" class="chevron h-6"></div>
    </div>

    <div
      class="skillDiv"
      :class="{ animGrand: selectedSkill != 'pro' }"
      @click="toggleSkill('pro')"
    >
      <div :style="{ '--color': colorPro }" class="chevron h-24">
        <h2><span style="font-weight: 700">Conduire</span> un projet</h2>
      </div>
      <div :style="{ '--color': colorProIn }" class="chevron h-auto" v-if="selectedSkill === 'pro'">
        <p>Je suis capable de planifier, organiser et suivre un projet tout en assurant la communication au sein de l’équipe et avec les parties prenantes.</p>
        <p><span class="font-bold">Alternance chez Divy</span></p>
        <p>
          La conduite de projet a constitué un aspect central de mon alternance. Chaque semaine, je
          participais aux réunions d’équipe pour faire le point sur l’avancement des projets et planifier les actions
          à venir. J’ai utilisé différents outils pour assurer le suivi et m’apprendre à prioriser les tâches, comme
          Trello, Flexio, Teams et notre ERP interne. Les réunions de suivi avec les clients m’ont également permis
          d’améliorer ma capacité à gérer un projet en conditions réelles et rédiger des comptes rendus. J’ai aussi
          eu l’occasion de participer à l’entièreté du cycle de vie d’un projet, de l’analyse de faisabilité à
          l’assistance après la mise en production. 
        </p>
        <br></br>

        <p><span class="font-semibold">Projets à l'IUT</span></p>
        <p>
          À l’IUT, j'ai dirigé et contribuer à plusieurs projets, dont le développement d’un casino en ligne et d'un ERP pédagogique (SAE de seconde et troisième année). Nous avons rédigé le cahier des charges, analysé les risques, réparti les tâches et suivi l’avancement du projet. Ces projets m’ont permis d’appliquer différentes méthodes de gestion (cascade, Agile).
        </p>
        <div class="flex flex-col justify-center items-center">
          <img class="h-96 max-sm:h-48" src="../assets/images/ERPpedagogique.png" />
          <p>SAE de troisième année : ERP pédagogique</p>
        </div>
        <div class="flex flex-row justify-center items-center">
          <div class="flex flex-col items-center">
            <img class="h-96 max-sm:h-48 m-4" src="../assets/images/SaePoster.png" />
            <p class="text-justify">
              Poster réalisé en équipe, il fallait creer un poster attirant l'attention, rapide à
              lire mais complet et agréable à la lecture.
            </p>
          </div>
          <div class="flex flex-col items-center">
            <img class="h-96 max-sm:h-48 m-4" src="../assets/images/SaeKafetKebab.png" />
            <p>Premier site web responsive que j'ai développé.</p>
          </div>
        </div>
        <p>
          J'ai également développé une application d'aide à la décision en rédigeant le cahier
          des charges et en analysant les risques potentiels. Il fallait également gérer l'équipe et
          suivre l'avancement du projet.
        </p>

        <br></br>
        
        <p><span class="font-semibold">Axes à renforcer</span></p>
        <ul>
          <li>Je souhaite améliorer mes compétences en gestion des risques sur des projets complexes.</li>
        </ul>
        <br></br>
        
        
        
      </div>
      <div :style="{ '--color': colorPro }" class="chevron h-6"></div>
    </div>

    

    
  </div>

  <div class="flex flex-col justify-center items-center mb-8">
    <p class="text-center">
      Voici la répartition mensuelle des missions par catégorie que j'ai effectué cette année chez Divy.
            </p>
    <img class="h-96 max-sm:h-48" src="../assets/images/graphiqueRepartition.png" />
  </div>
          
</template>

<style scoped>
.competencesDiv {
  margin: 0 auto;
  margin-bottom: 5em;
  max-width: 960px;
}

.skillDiv {
  margin-bottom: 6px;
}

.chevron {
  position: relative;
  padding: 12px;
  width: 100%;
}

.chevron:before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: 50%;
  background: var(--color, #ebd480);
  transform: skew(0deg, 3deg);
}

.chevron:after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  height: 100%;
  width: 50%;
  background: var(--color);
  transform: skew(0deg, -3deg);
}

h2 {
  position: relative;
  z-index: 1;
  text-align: center;
  color: white;
  font-size: 1.5em;
  font-weight: 500;
  top: 55%;
  transform: translateY(-50%);
}

p,
li,
img,
a {
  font-weight: 300;
  position: relative;
  z-index: 1;
  color: black;
}

p {
  text-align: justify;
  padding: 1em;
}

ul {
  padding-left: 5em;
}

img {
  border-radius: 1%;
}

.animGrand {
  transition: 0.5s ease;

  &:hover {
    transform: scale(1.05, 1.05);
  }
}
</style>

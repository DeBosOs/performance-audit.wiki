## Lighthouse test mobile
### Start lighthouse test
Om te beginnen test ik de site voor mobiele devices. Dat doe ik als volgt:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/16b209f0-4ab9-4a52-a323-3d3477e538e7" />

Dit zijn zijn de resultaten die daar uit kwamen: 

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d5e26090-793b-4d67-841b-c5ab20480300" />

### Cumulative layout shift
Het eerste probleem dat ik tegen kom is Cumulative layout shift:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bbc081ca-4d4a-442a-bd00-e98fa4492c39" />

Een layout shift is bijvoorbeeld een pop-up waardoor alle content net iets naar onder verplaatst. Al deze verplaatsingen samen zijn de cumulative layout shift. Zie hier onder een mooi voorbeeld hier van:

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d8bc5815-7159-4482-8301-981bf9fcc6f6" />

Ik kan alleen zelf met het voorbeeld dat de score geeft de layout shift niet vinden. Wel zie ik een stukje content dat te ver naar beneden staat... Dus wellicht is dit het?

<img width="399" alt="image" src="https://github.com/user-attachments/assets/0887d2e5-22df-4679-8af8-37a2c206dd4a" />

### Largest Content Pain
Het volgende dat ik tegen kwam was de Largest Content Pain (LCP)

<img width="500" alt="image" src="https://github.com/user-attachments/assets/673f8bde-319a-43b8-990c-3320c7e0dd8d" />

Dit is de content die het langste duurde met laden
hiervoor geldt:
<2.5s = goed
2.5s - 4s = verbetering nodig
>4s = slecht
Deze worden bijvoorbeeld veroorzaakt door een te grote image

### Unused JavaScript
Tot slot is er nog unused JS

<img width="500" alt="image" src="https://github.com/user-attachments/assets/6aad1d47-2097-455b-8f0b-d8ff650f717b" />

Dit spreekt redelijk voor zich. Er is javascript dat niet gebruikt wordt
Dit wordt wel geladen maar niet gebruikt. Dat zorgt er voor dat de pagina voor niks langer laadt


### Lighthouse test desktop
Dit zijn de resultaten van desktop

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ab35b1e7-f1d1-4894-b552-618ad949e5b7" />

Wat meteen op valt is dat de score 10% hoger is. En wanneer je naar de savings kijkt zijn er even veel verbeterpunten. Alleen zijn de savings nu een stuk lager en zijn de layout shifts een stuk minder.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8a707e40-ac5e-4536-9804-ae18e559d3ff" />


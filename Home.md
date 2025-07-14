# Welcome to the EnumExtenderJS wiki!

## How to extend enum

An Enum Extender for kubejs

The first step: go to kubejs/enum_extender.json and add the enum target.

belike:
<img width="526" height="130" alt="image" src="https://github.com/user-attachments/assets/f02f1f3a-6537-46f7-8441-33922a751dee" />


The format is [className]-[extenderScriptName].

Step 2: go to kubejs/enum_extender_scripts and add extender script.

belike:

<img width="247" height="224" alt="image" src="https://github.com/user-attachments/assets/b50a8449-a8bc-426f-9f52-31a2a2f7777e" /> \

<img width="787" height="124" alt="image" src="https://github.com/user-attachments/assets/b44400d9-b823-49d6-946e-8104fa605006" />

<img width="735" height="306" alt="image" src="https://github.com/user-attachments/assets/eca0cca3-fd21-4147-b0f5-90f3035bafd5" />


the method args is unique identifier for enum (VERY_HARD and THES_CREATE) and the normal arges
<img width="653" height="30" alt="image" src="https://github.com/user-attachments/assets/bed13b34-3fb6-4c20-b156-61bc9eb89908" />

the create method can only be used in extender scripts, and if you try use this method in other scripts(server or startup or client), thie method will do nothing and return null.

There is no code completion, but you can write it where there is code completion and then copy it :)

the JavaWapper in extender scripts also have class filte(copy from kubejs and probejs).

 
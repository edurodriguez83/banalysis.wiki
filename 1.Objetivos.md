#//1. OBJETIVOS:

##¿Qué se busca con el proyecto? ¿Cuál es el objetivo?
Análisis estadístico de los datos que arroja la interacción entre jugadores y servidores el juego Minecraft desde la perspectiva de las infracciones que se comenten en el juego, las denuncias y las penalizaciones.

##¿Qué resultado deseamos obtener mostrar?
Introducción a qué medimos.
¿Qué conclusiones voy a intentar llegar? ¿Voy a intentar demostrar alguna hipótesis?

##¿Qué es MC? 
http://minecraft.gamepedia.com/Minecraft_Wiki
Minecraft es un juego de construcción abierto inspirado en el juego Infiniminer, y creado por Markus Persson, el fundador de la compañía Mojang AB. El juego implica al jugador en la creación y destrucción de distintos tipos de bloques en un entorno en tres dimensiones por medio de un personaje con el que se pueden crear estructuras fantásticas y creaciones artísticas, a lo largo de los distintos servidores multijugador en sus múltiples modos de juego.

PLAYERS

SERVERS http://minecraft-es.gamepedia.com/Servidor
Los servidores de Minecraft permiten a los usuarios jugar en línea con otra gente. Pueden estar alojados en un servidor dedicado, o ser temporales y estar en una máquina doméstica.


BANS


##¿Qué son los bans? 
Understanding bans:
http://wiki.mcbans.com/display/MCBAN/Understanding+Bans

La diferencia entre 
Locales: all bans are local to the server that makes them. What this means is that one servers bans do not affect entrance to other servers
Globales:

##¿Qué es mcbans?
http://wiki.mcbans.com/display/MCBAN/MCBans+Wiki

MCBans is a banning solution for Minecraft, provided through the Bukkit plugin. The aim of the plugin is to provide server owners with a method of assisting in the prevention of griefers on their own and other's servers, using global bans. Local ban is a servers private ban on a player, and is not shared.

Play Mode
SinglePlayer
Multiplayer(Small Servers vs Big Servers)

###¿Que son los Bukkit plugin?
Our organization's aim is: to provide the Minecraft community with a powerful, well-designed and thought out solution to extending and controlling their servers.
http://dev.bukkit.org/
http://www.curse.com/bukkit-plugins/minecraft
http://www.curse.com/bukkit-plugins/minecraft/mcbans

http://dev.bukkit.org/bukkit-plugins/mcbans/

Bukkit Categories
Administrative tools: Administrative tools provide new commands and abilities for the owners of a server to do their job easier and faster.
Anti-greifing tools: Anti-Griefing tools provide new ways to help combat unwanted players by a variety of different means, from an advanced whitelist to logging their every action awaiting a rollback with a click of a button.
Web Administration tools: Administrating your server from within the game can be tedious at best. With these plugins you'll be able to do everything through a web interface, and you'll find yourself enjoying the tasks you previously hated.


MCBans is a banning plugin that also has an ability for servers to ban to the point where a player can no longer join a MCBans protected server due to the number of bans. The bans can be appealed within 60 days of being issued, and a server is required to provide proof for Global bans only. Local bans are generally hidden from view and do not cause a player to lose access to MCBans protected servers.

A Global ban is a ban that effects a user on a permanent scale by reducing their reputation from 10 downwards with every ban, the deduction depends on the server's own reputation. For the reason that, when users reach 0 reputation they get banned from accessing any MCBans server, there are strict guidelines that regulate the usage of such bans.
These bans are meant for high severity offenses in order to prevent griefers violating the same rules on other servers, and they are always monitored by the MCBans Staff so we can quickly remove any invalid bans.

##¿Porque son importantes los bans? 
¿A quién le sirve? A los server owners
Popularized in Minecraft by teams, griefing has become a serious problem for server administrators who wish to foster building and protect builders. 
Griefing: http://minecraft.gamepedia.com/Griefing
Griefing is the act of irritating and angering people in video games through the use of destruction, construction, or social engineering. Most players tend to dislike and frown upon griefing, while others feel it adds a certain degree of drama to the game. Trolling, however, is different from griefing, because afterwards players give their items back, and repair any damage they did.

Verbatims:
“I prefer playing alone. Too many places in servers that I can't go to because they are claimed or my place gets griefed (even in white-listed servers!). Also, I am a resource hog and like modifying the terrain to a massive degree. “

“Wow, that sounds like a super awesome project. Do you plan to release your work some time in the future?”

How to prevent griefing
While there is not much that can stop a determined griefer, there are ways for a server to mitigate the risks of being griefed. The following is a list of steps server owners can take to try to keep their server protected:
Protect the server with appropriate Bukkit anti-griefing plugins.

A los Server Owners. Servers  make their own decisions about users.

La importancia de la reputación de los servidores: A Servers Reputation means everything when it comes to how MCBans works. A servers reputation can be from .01 up to 3.0
 ¿Para qué? ¿Qué información les es relevante para tomar decisiones? 





##¿Qué necesito para poder llegar a ese objetivo ?
Datos     de calidad
mcbans,
¿cómo son esos datos? (Estudiar tipologías de conjuntos de datos)
Tienen una estructura fija, Volumen grande, necesidad de almacenar, se actualizan rápido, ¿cada cuánto se produce un ban? ¿Cuántos bans se producen al día?

###ALMACENAMIENTO
Almacenamiento con base de datos relacional

BBDD MCBANS

Herramientas: MySQL

###EXTRACCIÓN
Extracción mediante técnicas de webscraping
Herramientas: Python


###Técnicas de análisis estadístico
    
¿Qué voy a hacer para obtener esas conclusiones?¿Qué técnicas y herramientas voy a utilizar?
Técnicas (Metodología):
Análisis estadístico descriptivo del conjunto de datos. Necesitamos entender qué esta pasando a través de los datos.
Análisis estadístico inferencial, para generar modelos, hacer predicciones sobre cómo se comportará en el futuro.
Herramientas:
Python, IPython, Pandas


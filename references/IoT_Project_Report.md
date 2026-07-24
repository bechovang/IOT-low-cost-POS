Chapter 54
Arduino and NodeMCU-Based Smart
Soil Moisture Balancer with IoT
Integration
MubarakK.Kankara,AlImtiaz ,ImranChowdhury ,
Md.KhalidMahbubKhan ,andTaslimAhmed
Abstract Withoutpropermoistureinthesoil,theprocessofagriculturecanfallin
danger,whichcanleadtoevenaneconomiccollapseforacountry.However,over-
irrigation,underirrigation,orimproperwaterdistributioncanresultincropdamage
andreducedproductivity,whichleadstowasteofvaluableresourcesincludingwater.
To contribute to addressing this issue, a smart soil moisture balancer is developed
based on Internet of Things (IoT), with the help of a soil moisture sensor, water
pumpcontrol,waterflowmeter,waterlevelindicator,ArduinoUno,andNodeMCU
withbuilt-inWi-Fi(IEEE802.11bDirectSequence)module.Thedevelopedsystem
intelligentlycontrolstheirrigationpump’sswitchingbasedonthedatacollectedfrom
asoilmoisturesensor.Thewaterlevelindicatorprovidesdataonwateravailability
in the storage, and the water flow meter provides data on water flow rate, which
gets transmitted to the ThingSpeak IoT server that stores the data and generates
graphs to help with the analysis and making future decisions. A prototype of the
developedsystemismade,verified,andtestedtobeworkingperfectlyasdesigned
andprogrammed.Intheexperimentwiththeprototype,itisfoundthatthesystem
saves 36.17% of water in case of sandy soil, 37.08% and 32.90% in case of clay
soilandloamysoil,respectively.Onaverage,thesystemsaves35.38%ofthewater,
whichinturncansaveotherintertwinedresourcesliketimeandenergy,keepingthe
efficiencyoftheirrigationsystem.
B
M.K.Kankara( )·A.Imtiaz·Md.K.M.Khan
DepartmentofComputerScienceandEngineering(CSE),UniversityofInformationTechnology
andSciences(UITS),Dhaka1212,Bangladesh
e-mail:mubarakabeer2015@gmail.com
I.Chowdhury
DepartmentofElectricalandElectronicEngineering(EEE),UniversityofInformation
TechnologyandSciences(UITS),Dhaka1212,Bangladesh
T.Ahmed
DepartmentofElectricalandElectronicEngineering(EEE),RajshahiScienceandTechnology
University(RSTU),Natore6400,Bangladesh
©TheAuthor(s),underexclusivelicensetoSpringerNatureSingaporePteLtd.2023 621
C.So-Inetal.(eds.),InformationSystemsforIntelligentSystems,SmartInnovation,
SystemsandTechnologies324,https://doi.org/10.1007/978-981-19-7447-2_54

622 M.K.Kankaraetal.
54.1 Introduction
Asaresultofbothpopulationgrowthandrisingearnings,fooddemandisexpectedto
keeponrisingaswell.AspertheUnitedNations’(UN)WorldPopulationProspects:
the 2017 Revision, the total world population will grow from 7.8 to 9.8 billion in
2050 [1], resulting in more mouths to feed. Developing countries will account for
the vast majority of population growth. Because of this, the required amount of
foodisexpectedtotouchnearly3billiontonsby2050,accordingtotheUN.This
increaseddemandforfoodrequiredincreasedandoptimalusageofeveryprocessin
agriculture,oneofwhichisirrigation.Currentirrigationsystemsaremostlymanual
thatcauseswasteofwater,andenergy,andarenotidealforoptimalyields.Agriculture
uses 85% of available freshwater resources worldwide, according to World Bank
statistics,andthispercentagewillcontinuetogrowasaresultofpopulationgrowth
and increased food demand. As a result, there is a pressing need to make water
management systems reliant on science and innovation, including technological,
agronomic,managerial,andinstitutionaladvances.Wecanhandlewaterwasteand
maximize scientific techniques in irrigation systems by applying technology and
innovation,whichwillsignificantlyimprovewaterusageandefficiency.Oneofsuch
technologies is the IoT which is booming currently in the agriculture and farming
sectorinoptimizingeverystepoftheprocess,includingirrigation[2–4].
IoT enables us to capture data from various devices called “things” which can
be sensors, computers, smartphones, household appliances, or other objects. This
information can then be stored in the cloud or web saver and can be retrieved
later to improve decision-making. This technology plays an outstanding role in so
manyfields,andagricultureisnotleftbehind.TheIoTframeworkcomprisesweb-
enabledsmartdevicesthatuseembeddedtechnologieslikeprocessors,sensors,and
communicationhardwaretostore,transmit,andrespondtodatacollectedfromtheir
surroundings.SensordataisexchangedbetweenIoTsensorsvialinkingtoanIoT
gatewayorotheredgenode,whereitiseithersenttoaserverforstorageorprocessed
locally. These devices often communicate with one another and take action based
ontheinformationtheyshare.Thegadgetscarryoutafairamountofworkwithout
humanintervention,buthumansmayusethemtosetthemup,transmitcommands,
andretrievedata[5,6].ThemajorcomponentsoftheIoTareshowninFig.54.1.
The rapid rise of IoT-based technologies is upgrading virtually every industry,
shiftingtheindustryawayfromstatisticaltoquantitativetechniques.Incurrenttimes,
farmershavebeenutilizingmostlymanualirrigationsystemsthroughmanualcontrol
in which the irrigation is performed at a regular interval which leads to improper
utilization of water and sacrificing productivity. Through automation, IoT has the
abilitytomakeagriculturalindustrymeasuresmoreproductivebyminimizinghuman
interference,whicheffectivelycanbecalledsmartagriculture.
Acomprehensivestudyhasbeencarriedoutinrecentyearswheresomeoftheeffi-
cientandeffectiveIoT-basedtechnologieswererecommendedinthetopicofinterest
[2,3,7–22].In[2],theauthorshavetriedtosolvethementionedissuesbydeveloping
anIoT-basedsmartirrigationsystemusingArduinoUnoandBluetoothtechnology

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 623
Fig.54.1 MajorcomponentsofIoT(https://www.rfpage.com/)
bymonitoringthesoilmoisturelevel.In[4,9],theauthorsusedNodeMCUandits
Wi-Fi module for developing the IoT-based smart irrigation system by monitoring
thesoilmoisture,temperature,humidity,etc.In[16],theauthorsusedanAVRmicro-
controllerandESP8266Wi-FimodulefordevelopingtheIoT-basedsmartirrigation
systembymonitoringnotonlythesoilmoisturebutalsothehumidity,lightinten-
sity,andtemperature.Thissmartagriculturalmarketisestimatedtogrowto$11.23
billioninUS(UnitedStates)dollarsby2022,asper2017’sResearchandMarkets
Forecast. With an annual growth rate of 20% continuously, the global market size
ofsmartagricultureisforecastedtotripleby2025to$15.3billion(particularlyin
comparisonwithjustaround$5billionin2016).Inresponsetothat,theagriculture
industryandfarmersarealreadyintoIoT-basedsolutionsthatallowfarmerstomini-
mizewasteandincreaseefficiencyfromthenumberoffertilizersusedtotheamount
ofwatermadeavailablebythefarmertohiscropsefficiently,savingtheresources
likewater,energy,etc.
Keeping the discussed issues in mind, the developed soil moisture balancer
presented in this paper is intended to overcome the unnecessary water flow into
the agricultural lands by alerting the pump control to either turn ON or OFF with
respecttothesoildrynessorwetness,basedonmeasuredsoilmoisturecontentand
theamountofwaterusage.Thecentralprocessingunitofthesystemalsoincludesa
communicationgatewaysuchasaWi-Fimodule,tosenddatatoanIoTserverinreal
time,andrelaytheinformationtotheuser’sdevicesuchasacomputerorhand-held
deviceslikeasmartphoneortabletforanalysis.

| 624 |     | M.K.Kankaraetal. |
| --- | --- | ---------------- |
Table54.1 System’s
|     | Components/devices | ID/remarks |
| --- | ------------------ | ---------- |
componentsandperipheral
| devices | ArduinoUnoR3                | ATmega328Pbased       |
| ------- | --------------------------- | --------------------- |
|         | NodeMCU                     | ESP8266-12E           |
|         | Waterlevelindicator         | P35,floating          |
|         | Waterflowmeter              | YF-S201,hall-effect   |
|         | Soilmoisturesensor          | FC-28                 |
|         | Organiclight-emittingdiodes | 0.96(cid:2)(cid:2)12C |
(OLED)
16×2LCD
Liquid–crystaldisplay(LCD)
|     | Relay | LM393,singlechannel |
| --- | ----- | ------------------- |
voltagecomparator
|     | Pumpcontrol     | Minisubmersible |
| --- | --------------- | --------------- |
|     | Breadboard      | MB-102,full     |
|     | Connectingwires | Jumper,MMMFFF   |
54.2 MethodsandMaterials
54.2.1 ComponentsandPeripheralDevices
Thedevelopedsoilmoisturebalancersystemincorporatesvariouselectronicdevices
andcomponents,e.g.,anArduinoandaNodeMCUboardasthebrainsofthesystem,
sensorstomeasuresoilmoisture,waterlevel,andwaterflow,acontrollertocontrol
equipment like the pump, displays to present information, etc., to do its intended
function.ThetotallistofrequiredcomponentsandtoolsisprovidedinTable54.1.
54.2.2 SystemModelandBlockDiagram
Thedevelopedsystemiscomprisedofbothequipmentandcomputerprograms.On
theequipmentside,3(three)typesofsensorsareutilizedtomeasuresoilmoisture,
water level, and water flow. Subsequently, an Arduino Uno and a NodeMCU are
used as the IoT design platforms, where the NodeMCU coordinates with its built-
in Wi-Fi module to transfer the data to an IoT server (ThingSpeak). In addition, 2
(two)displaysareusedtoshowtheresultsaswell.Ontheprogrammingside,aset
of computer codes is written to perform the desired functions. A block diagram is
presentedinFig.54.2toprovideaneasyvisualizationoftheentiresystem.Fromthe
diagram, a discrete idea of all the incorporated modules/devices and their respon-
sibilitiescanbeachieved onamacrolevel.OntheinputsideoftheArduinoUno,
thereare2(two)sensors:soilmoistureandwaterlevel;andontheoutputside,there
isanLCDdisplayandarelaymodule.OntheinputsideoftheNodeMCU,thereis

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 625
Fig.54.2 Blockdiagramofthedevelopedsystem
awaterflowmeter;andontheoutputside,thereisanOLEDdisplay.Thebuilt-in
Wi-Fi module of the NodeMCU is used to connect the system to the ThingSpeak
server.
54.3 ElectronicCircuit/HardwareInterfacing
ArduinoUnoR3andNodeMCUESP8266-12Eareusedtomakedecisionssuchas
turning ON the water pump and sending results to the cloud based on data from
sensors. Figure 54.3 shows the schematic of circuit interfacing of the developed
system,wherethesoilmoistureandwaterlevelsensorsareinterfacedtotheArduino’s
A0andpin-2,respectively,andtherelayandLCDdisplayarecontrolledbypin-3and
pin-4,5,respectively.ThewaterflowmeterisinterfacedtoNodeMCU’sD4,andthe
OLEDdisplayiscontrolledbyD1andD2,respectively.Thecompleteinterfacingis
betterdepictedinTables54.2and54.3.
54.4 SoftwareProgrammingandIoTServerIntegration
54.4.1 ProgrammingFlowchart
Both Arduino and NodeMCU are microcontroller-based devices. The microcon-
trollerusedinanArduinoisATmega328PfromAtmel.TheESP8266inaNodeMCU
isalow-costWi-Fichipthathasamicrocontrollercapability.Therefore,thefunc-
tionalityofanArduinoandNodeMCUdependsontheprogrammingthatfollowsthe
generalattributesofAtmegaandESP8266programming.TheArduinoIDEsoftware
isusedtoprogrambothArduinoUnoandNodeMCU.Theprogrammingcodesthat
are written for the system in the presented work are described using the flowchart

| 626 |     |     | M.K.Kankaraetal. |     |
| --- | --- | --- | ---------------- | --- |
Fig.54.3 Circuitschematic/hardwareinterfacing
Table54.2 InterfacingbetweenArduinoUnoanditscomponents(pin-to-pin)
ArduinoUno Soilmoisturesensor Waterlevelindicator LCDdisplay Relay
| GND     | GND       | GND(−) | GND | GND |
| ------- | --------- | ------ | --- | --- |
| VCC(5V) | VCC       |        | VCC | VCC |
| Pin-5   |           |        | SDA |     |
| Pin-4   |           |        | SCL |     |
| A0      | AO(anode) |        |     |     |
| Pin-2   |           | VCC(+) |     |     |
| Pin-3   |           |        |     | IN  |
Table54.3 InterfacingbetweenNodeMCUanditscomponents(pin-to-pin)
| NodeMCU | Waterflowmeter     |     | OLEDdisplay |     |
| ------- | ------------------ | --- | ----------- | --- |
| Vin     | Red(VCC)           |     |             |     |
| GND     | Black(GND)         |     | GND         |     |
| D4      | Yellow(halleffect) |     |             |     |
| 3V3     |                    |     | VCC         |     |
| D1      |                    |     | SCL         |     |
| D2      |                    |     | SDA         |     |

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 627
inFig.54.4.Accordingtotheflowchart,everytimethesoilmoisturesensorsenses
dryness the system checks for water availability through the water level indicator
anddecideswhetherthewaterpumpshouldbeturnedONorOFF.Thesystemkeeps
therecordoftherateandvolumeofwaterflowusingthewaterflowmeterandsends
thedatatotheThingSpeakIoTserver.
54.4.2 SensorsandParameterSetup
Soil Moisture Sensor. The level of the soil moisture sensor changes based on the
soil’s resistance [23, 24]. The driver LM393 voltage comparator relay is a double
differentialmeasuringstickthatcomparesthesensor’stensiontoa5Vvoltagelevel.
Thesensorvaluesrangefrom0to1023;0beingthewetteststateand1023beingthe
drieststate.Basedonthesoilattributethecalibrationofthesoilmoisturesensorcan
bechangedinprogramming,whichisdoneinthefollowingway:
if (sensorValue <= 500){ //Soil Value Level Reached
digitalWrite(PumpMotor,HIGH); //Pump OFF
lcd.setCursor(8,1);
lcd.print("PUMPOFF")
WaterLevelIndicator.Thewaterlevelindicatorincludesareed-magneticswitch
withfloatingmagnetsthatleadswhenwaterisavailable.WhentheArduinoUnoreads
thestatusofthesoilmoistureusingthesoilmoisturesensorandthesoilhappensto
bedry,thenitcheckstheavailabilityofwaterinthewaterstorageusingthewater
levelsensor.Ifthewaterisavailablethenthesystemnotifieswiththetext“WATER
OK”ontheLCDscreen,thenthepumpturnsONandautomaticallyturnsOFFwhen
an adequate amount of water is supplied. The pump control is driven by a relay
circuit.However,whenwaterisunavailable,thenthesystemnotifieswithatext“NO
WATER”ontheLCDscreen.Foranyothercondition,thepumpremainsOFFand
thestatusofthemoistureandpumpwillbedisplayedontheLCDscreen.
Water Flow Meter. When the pump control is turned ON, the water passes
throughthewaterflowmeter.Everyrevolutionofthemeterproducesanelectrical
pulse from an inbuilt magnetic hall-effect sensor. Counting the pulses from the
sensor’s output can be used to calculate the water flow rate. Each pulse contains
about2.25ml.Thoughthissensoristheleastexpensiveandoneofthebest,itisnot
themostaccurateoneasthevalueofwatervolumefluctuatesslightlydependingon
sensororientation,fluidpressure,andflowrate.Asignificantamountofcalibration
is required to achieve a precision of more than 10%. But for the proof of concept
andmakingtheprototype,thissensorisusedasitisoneoftheleastexpensiveones.
Becausethepulsesignalisasimplesquarewave,loggingitandconvertingittoliters
perminuteusingtheformulabelowmakesitsimple[25].
F
= Q(L/min) (54.1)
7.5

628 M.K.Kankaraetal.
Fig.54.4 Programmingflowchartofthedevelopedsystem

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 629
where F isthepulsefrequencyinhertz(Hz),and Q isthedischargeorwaterflow
rate.Thepulsefrequencydependsonthewaterspeed,andwaterspeeddependson
thepressurethatdrivesthewaterthroughthepipelines.Thereisaknownandconstant
cross-sectionalareaofthepipe,andifthewatervelocityisknown,thewaterflow
ratecanbecalculatedas
|     |     |     | (cid:2) (cid:3) |     |        |
| --- | --- | --- | --------------- | --- | ------ |
|     | Q = | A×V | m3/s            |     | (54.2) |
where Aisthecross-sectionalareaofthepipeandV isthewatervelocity.Fromthe
previousequationofwaterflowrate,thevolumeofwatercanbecalculatedas[25]
1
|     | Watervolume= | Q×t(s)× |     | (L) | (54.3) |
| --- | ------------ | ------- | --- | --- | ------ |
60(s)
|              | F(pulses/s) |     |        | 1   |     |
| ------------ | ----------- | --- | ------ | --- | --- |
| Watervolume= |             |     | ×t(s)× | (L) |     |
(54.4)
|     |     | 7.5 |     | 60(s) |     |
| --- | --- | --- | --- | ----- | --- |
pulses
|     | Watervolume= |     |     | (L) | (54.5) |
| --- | ------------ | --- | --- | --- | ------ |
7.5×60(s)
wheret isthetimeelapsedforwaterflowinseconds.
54.4.3 SettingUpIoTServer(ThingSpeak)
InordertobecalledIoT,theend-pointsystemsordevicesneedtobeconnectedto
acloudservertobeabletostoredataandmakeanalyticaldecisions.Forthework
presentedinthispaper,thepopularIoTplatformThingSpeakischosen.Thereare
somestepstointegratetheenddevicewithThingSpeak.Agistofwhichiscreating
channelsfordifferenttypesofdata,generatingAPIKeysforeachtypeofdata,and
incorporatingtheAPIKeysinthewrittencodefortheenddevice.
AftergeneratingtheAPIkeystheincorporationinthewrittencodeisdoneinthe
following manner. For the proof of concept and demonstration purpose, only one
channelcreationforthewaterflowmeterisshown(Fig.54.5).
String apiKey = "KBD1JSZTUKCXJ15V";
const char *ssid = "mubarak";
const char *pass = "005kkr”;"

630 M.K.Kankaraetal.
Fig.54.5 Listofthecreatedchannel(s)
54.5 ResultsandDiscussion
54.5.1 PrototypeImplementation
The developed soil moisture balancer system presented in this paper is practically
implementedbasedontheblockdiagramandcircuitdesigndiscussedaboveusingthe
componentsandperipheraldevicesmentionedinTable54.1.Thewrittenprogram-
ming code based on the flowchart discussed above is burnt on the Arduino Uno
and NodeMCU to achieve its functionality. The implemented prototype is created
by interfacing all the electronic components using full-size MB-102 breadboards.
Almost all the components in the system are running on a 5 V DC supply, except
fortheOLEDscreenwhichtakes3.3VDC.Figure54.6showstheprototypeofthe
practicaldevicewiththelabelingofitscomponents.
54.5.2 ResultsfromPrototypeTesting
Inordertotesttheprototype,thesoilmoisturesensorisburiedinsidesomedrysoil
surface(Fig.7c)carefullykeepingthefactinmindthatthesensorwiringsarenot
waterproof.Forprecisionsensing,itisrecommendedtopositionthesensornearthe
roots of the plants. The water level indicator is placed in the water storage (tank),
andthewaterflowmeterisalreadyconnectedthroughtheoutputpipeline.Afterthe
poweristurnedON,thesystemworkedasdesignedandprogrammedbydelivering
watertothesoil.TheLCDscreenshowedthesoilmoisturesensor,wateravailability,
andpumpstatus(Fig.7a);andtheOLEDscreenshowedthewaterflowrateandwater

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 631
Fig.54.6 Implementedprototypeofthedevelopedsystemwithlabeling
volume(Fig.7b).TheIoTserverstatusisalsocheckedandFig.54.8showsthatthe
createdchanneldata(waterflowmeter)istransferredtotheThingSpeakserver.
Fig.54.7 Prototypetesting.aSoilmoisturesensor,wateravailability,andpumpstatus.bWater
flowrateandwatervolume.cCalibratingsoilmoisturesensorforclaysoil

| 632 |     |     | M.K.Kankaraetal. |
| --- | --- | --- | ---------------- |
Fig.54.8 SensordataisbeingtransferredtotheThingSpeakserver
54.5.3 ExperimentalResultsBasedonSoilTypes
Thelevelofsoilmoisturevariesfordifferenttypesofsoil.So,anexperimentisdone
takingthe3(three)typesofsoil(clay,loamy,andsandy)intoaccountbycalibrating
thesoilmoisturesensorthresholdasperthesensitivityofeachsoiltypetoobserve
howthewaterconsumptionbysoilvaries,withandwithoutusingthesoilmoisture
sensor.TheobtainedexperimentalresultsareshowninTables54.4and54.5.
Table54.4 Resultsforvariationinwaterconsumptionusingsoilmoisturesensor
Soiltype Time Moisturelevel(dry Moisturelevel(wet Watervolumein
|                    | condition) | condition) | liters(L) |
| ------------------ | ---------- | ---------- | --------- |
| Sandy 08:00:03a.m. | 1023       | 450        | 1.80      |
| 10:04:08a.m.       | 1000       | 446        | 1.79      |
| 12:03:00p.m.       | 1021       | 448        | 1.81      |
| Clay 08:30:28a.m.  | 1022       | 288        | 1.49      |
| 11:30:08a.m.       | 1001       | 296        | 1.52      |
| 03:00:06p.m.       | 1014       | 290        | 1.53      |
| Loamy 09:00:26a.m. | 1021       | 459        | 1.70      |
| 11:04:33a.m.       | 1010       | 457        | 1.67      |
| 01:09:50p.m.       | 1020       | 460        | 1.71      |

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 633
Table54.5 Resultsforvariationinwaterconsumptionwithoutusingsoilmoisturesensor
| Soiltype | Time         | Watervolumeinliters(L) |
| -------- | ------------ | ---------------------- |
| Sandy    | 08:00:46a.m. | 2.71                   |
|          | 10:08:18a.m. | 2.95                   |
|          | 12:01:11p.m. | 2.80                   |
| Clay     | 08:39:12a.m. | 2.30                   |
|          | 12:39:09a.m. | 2.50                   |
|          | 03:00:18p.m. | 2.41                   |
| Loamy    | 09:00:39a.m. | 2.72                   |
|          | 11:04:10a.m. | 2.21                   |
|          | 01:05:59p.m. | 2.63                   |
54.5.4 Discussion
AveragingthedatafromTables54.4and54.5,thedifferencesinwaterconsumption
betweenthecaseswhenthesoilmoisturesensorisusedandnotusedarecalculated
andshowninFig.54.9.Also,thepercentageofwaterconsumptionforthecasewhen
thesoilmoisturesensorisusedwithrespecttothecasewhenthesensorisnotused
arecalculatedandpresentedinTable54.6.AccordingtoTable54.6,usingthesoil
moisturesensor36.17%(100−63.83)ofwaterissavedinthecaseofsandysoil,
37.08%(100−62.92)savedinthecaseofclaysoil,and32.90%(100−67.10)in
caseofloamysoil.
Fig.54.9 Comparisonofwaterconsumptionbetweenusingsoilmoisturesensorandwithoutusing
thesensor

634 M.K.Kankaraetal.
Table54.6 Percentageofwaterconsumptionforusingsoilmoisturesensorwithrespecttonot
usingthesensor
Soiltype Avg.watervolumewith Avg.watervolumewithout %Waterconsumptionwith
sensor(inL) sensor(inL) sensor
Sandy 1.80 2.82 63.83
Clay 1.51 2.40 62.92
Loamy 1.69 2.52 67.10
FortheproofofconceptinthecaseofincorporatingIoTinthedevelopedsystem,
onlyonesensor’s(waterflowmeter)dataisbeingchanneledtotheserver.Butchan-
nelingthesoilmoisturesensor’sdatawouldprovideadiverseanalyticaladvantage
forbetterdecision-making,whichisunderconsiderationinthenextimprovement.
In case of testing the developed system for water consumption by 3 (three) types
of soil, a 2-L water bottle is used to contain loamy soil, a 2-L and 550-ml plastic
bucketsareusedtocontainclaysoilandsandysoil,respectively.Theresultantdata
mayvaryifthesamplesizeschange.
The work refers to the fact that the methodology used to track the moisture
contentofthesoilhereallowsagriculturaliststousemoisturecalculationandauto-
matic irrigation with the potential to eliminate unnecessary irrigation cycles and
save a huge amount of water. The developed system is feasible and cost-effective
foroptimizingtheirrigationsysteminsmall-scalefarmsbyembeddingmultiplesoil
moisturesensors,andprobablymultiplewaterpumpsdependingonthesizeofthe
field.
54.6 Conclusion
Toaddresstheefficiencyoftheirrigationsystem,andsavepreciousresources,the
presented system is developed. According to the system, the water releases to the
fieldonlywhenitisrequiredbasedonthesoilmoisturelevel.Thisisaccomplishedby
sensingthesoilmoistureusingtheFC-28moisturesensorandaccordinglycontrolling
thewaterpumpusingtheLM393relaycontroller.Thisprocessproceedsonlywhen
thestoragehasenoughwater,whichisdeterminedbytheP35waterlevelindicator.
Also,theamountofwaterbeingreleasediscalculatedbytheYF-S201waterflow
meter, which gets stored in the IoT server ThingSpeak in real time for producing
analytics and fine-tuning future decisions. The prototype of the developed system
istestedaccordingtothedesignandprogramming.Indoingso,itisfoundthatthe
system saves 36.17% of water in case of sandy soil, 37.08% in case of clay soil,
and 32.90% in case of loamy soil. Overall, the system saves 35.38% of the water
onaverage,whichinturncansaveotherintertwinedresourcesliketimeandenergy,
increasingtheprofitmarginforfarmers.Futurescopesofthepresentedworkmay
involve(i)incorporatinghumidity,temperature,andothersensors,(ii)introducing

54 ArduinoandNodeMCU-BasedSmartSoilMoistureBalancerwithIoT… 635
cloud controlling, (iii) providing moisture adjustment mechanisms based on crop
type,etc.
References
1. WorldPopulationProspects:The2017Revision|UnitedNations,https://www.un.org/en/desa/
world-population-projected-reach-98-billion-2050-and-112-billion-2100
2. Ashwini,B.V.:AstudyonsmartirrigationsystemusingIoTforsurveillanceofcrop-field.Int.
J.Eng.Technol.7,370–373(2018).https://doi.org/10.14419/ijet.v7i4.5.20109
3. Madushanki,A.A.R.,N,M.,A.,W.,Syed,A.:AdoptionoftheInternetofThings(IoT)in
agriculture and smart farming towards urban greening: a review. Int. J. Adv. Comput. Sci.
Appl.10,11–28(2019).https://doi.org/10.14569/IJACSA.2019.0100402
4. Vijay,Saini,A.K.,Banerjee,S.,Nigam,H.:AnIoTinstrumentedsmartagriculturalmonitoring
andirrigationsystem.In:2020InternationalConferenceonArtificialIntelligenceandSignal
Processing(AISP),pp.1–4.IEEE(2020)
5. Farooq,H.,Rehman,H.U.R.,Javed,A.,Shoukat,M.,Dudely,S.:AreviewonsmartIoTbased
farming. Ann. Emerg. Technol. Comput. 4, 17–28 (2020). https://doi.org/10.33166/AETiC.
2020.03.003
6. Antony,A.P.,Leith,K.,Jolley,C.,Lu,J.,Sweeney,D.J.:Areviewofpracticeandimplementa-
tionoftheInternetofThings(IoT)forsmallholderagriculture.Sustainability12,3750(2020).
https://doi.org/10.3390/su12093750
7. Glória,A.,Dionisio,C.,Simões,G.,Cardoso,J.,Sebastião,P.:Watermanagementforsustain-
ableirrigationsystemsusingInternet-of-Things.Sensors20,1402(2020).https://doi.org/10.
3390/s20051402
8. Hsu,W.-L.,Wang,W.-K.,Fan,W.-H.,Shiau,Y.-C.,Yang,M.-L.,Lopez,D.J.D.:Application
ofInternetofThingsinsmartfarmwateringsystem.SensorsMater.33,269(2021).https://
doi.org/10.18494/SAM.2021.3164
9. Sai,T.,Proeung,B.,Tep,S.,Chhorn,S.,Pec,R.,Nall,V.,Ket,P.,Oeurng,C.,Hel,C.:Proto-
typingofsmartirrigationsystemusingIoTtechnology.In:20217thInternationalConference
onElectrical,ElectronicsandInformationEngineering(ICEEIE),pp.1–5.IEEE(2021)
10. Nagaraj, P., Muneeswaran, V., Pallikonda Rajasekaran, M., Muthamil Sudar, K., Sumithra,
M.:ImplementationofautomaticsoilmoisturedearthtestanddataexertionusingInternetof
Things.In:EmergingTechnologiesinDataMiningandInformationSecurity,pp.511–517.
Springer,Singapore(2021)
11. Sharma, B.B., Kumar, N.: IoT-based intelligent irrigation system for paddy crop using an
internet-controlledwaterpump.Int.J.Agric.Environ.Inf.Syst.12,21–36(2021).https://doi.
org/10.4018/IJAEIS.20210101.oa2
12. Bentabet,D.:Cloud-IoTplatformforsmartirrigationsolutionbasedonNodeMCU.In:Lecture
NotesinNetworksandSystems,pp.689–696.Springer,Cham(2021)
13. Nadhori,I.U.,Udin,M.,AlRasyid,H.,Ahsan,A.S.,Mauludi,B.R.:InternetofThingsbased
intelligentwatermanagementsystemforplants.In:2ndInternationalConferenceonSmart
andInnovativeAgriculture(ICoSIA2021),pp.331–336.AtlantisPress(2022)
14. Drakshayani,S.,LaksmiManjusha,Y.,Ramadevi,P.,Madhuravani,V.,Suguna,K.R.:Smart
plantmonitoringsystemusingNodeMCU.In:2022InternationalConferenceonElectronics
andRenewableSystems(ICEARS),pp.525–530.IEEE(2022)
15. Khoa,T.A.,Trong,N.M.,BaoNhu,L.M.,Phuc,C.H.,Nguyen,V.,Dang,D.M.:Designofasoil
moisturesensorforapplicationinasmartwateringsystem.In:2021IEEESensorsApplications
Symposium(SAS),pp.1–6.IEEE(2021)
16. Subashini,M.M.,Das,S.,Heble,S.,Raj,U.andKarthik,R.:InternetofThingsbasedwireless
plantsensorforsmartfarming.Indones.J.Electr.Eng.Comput.Sci.10,456(2018).https://
doi.org/10.11591/ijeecs.v10.i2.pp456-468

636 M.K.Kankaraetal.
17. Srilakshmi,A.,Rakkini,J.,Sekar,K.R.,Manikandan,R.:AcomparativestudyonInternetOf
Things(IoT)anditsapplicationsinsmartagriculture.Pharmacogn.J.10,260–264(2018).
https://doi.org/10.5530/pj.2018.2.46
18. Kiani,F.,Seyyedabbasi,A.:WirelesssensornetworkandInternetofThingsinprecisionagri-
culture.Int.J.Adv.Comput.Sci.Appl.9,99–103(2018).https://doi.org/10.14569/IJACSA.
2018.090614
19. Muley,R.J.,Bhonge,V.N.:InternetofThingsforirrigationmonitoringandcontrolling.In:
AdvancesinIntelligentSystemsandComputing,pp.165–174.Springer,Singapore(2019)
20. G.S.Campos,N.,Rocha,A.R.,Gondim,R.,CoelhodaSilva,T.L.,Gomes,D.G.:Smartand
green:anInternet-of-Thingsframeworkforsmartirrigation.Sensors20,190(2019).https://
doi.org/10.3390/s20010190
21. KyuPark,J.,Kim,J.:Agriculturalenvironmentmonitoringsystemtomaintainsoilmoisture
usingIoT.J.InternetThingsConverg.6,45–52(2020).https://doi.org/10.20465/KIOTS.2020.
6.3.045
22. Sanjeevi, P., Prasanna, S., Siva Kumar, B., Gunasekaran, G., Alagiri, I., Vijay Anand, R.:
PrecisionagricultureandfarmingusingInternetofThingsbasedonwirelesssensornetwork.
Trans.Emerg.Telecommun.Technol.31,e3978(2020).https://doi.org/10.1002/ett.3978
23. Chowdhury,I.,Binzaid,S.:AgriTronX—asolarpoweredoff-gridautomatedcultivationsystem
applicablealsoinPiperBetle(paan)growth.In:2012InternationalConferenceonInformatics,
Electronics&Vision(ICIEV),pp.320–325.IEEE(2012)
24. Binzaid,S.,Chowdhury,I.:Soilerosionpreventionbysustainablephytoremediationprocess
usingsolarirrigationandfertilizationsystem.Int.J.Sci.Res.Publ.4,1–13(2014)
25. Admin:IoTWaterFlowMeterusingESP8266&WaterFlowSensor.https://how2electronics.
com/iot-water-flow-meter-using-esp8266-water-flow-sensor/
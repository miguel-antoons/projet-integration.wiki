# End 2 End

## E2E c'est quoi ?

Les tests End to End (de bout en bout) sont une technique utilisée pour vérifier si une application (web, mobile…) se comporte comme prévu, du début à la fin.
Ils consistent à vérifier que l’utilisateur final puisse achever les principaux scénarios d’utilisation de l’application. Cependant, dans le monde du mobile, on parle plus souvent de tests UI ( User Interface ) .

### Les limites

* On ne teste que ce qui est accessible par l’utilisateur final.
* Ces tests sont souvent fragiles et peu adaptable.
* Ils prennent du temps à mettre en place et sont lourds à exécuter.
* Ils valident quelques scénarios, mais ne remplacent pas l'utilisateur final. 

## Nos options

### Firebase Test Lab

![](https://i.ytimg.com/vi/4_ZEEX1x17k/maxresdefault.jpg)

### Espresso

![](https://i1.wp.com/peirr.com/wp-content/uploads/2016/06/espresso_test_recorder-e1465550966921.png?fit=700%2C342&ssl=1)


### Appium

![](https://www.testorigen.com/wp-content/uploads/2018/03/Learn-How-to-Download-and-Install-Appium-in-Windows.jpg)

### Selendroid

![](http://selendroid.io/images/selendroid-logo.png)

C'est un Framework d'automatisation de test pour plusieurs types d'applications mobiles: 
* Native
* Hybride
* Mobile

Il fonctionne sur émulateur et smartphone

## Nos tests

### Nous avons d'abord utilisé Espresso, mais ces tests sont lourds à exécuter et sont très capricieux, car il demande un long débogage après leur enregistrement. Nous le avons donc abandonné au profit de Firebase TestLab. Néanmoins, ils se trouvent toujours dans le dossier AndroidTest sous le nom de UITestsV2. Firebase TestLab record un fichier json que nous devons importer sur le site afin de lancer une simulation. Voici les résultats de nos derniers tests:

![](https://raw.githubusercontent.com/miguel-antoons/projet-integration/develop/androidApp/src/androidTest/resultats.png)


![](https://00f74ba44bd7f0225d16eb5f2d2d98ca36ae20128b-apidata.googleusercontent.com/download/storage/v1/b/test-lab-2srcw859it26q-yphm7cs8hxz3s/o/web-build_2021-12-22T22:39:02.462Z_1zms%2Fblueline-28-en_US-portrait%2Fartifacts%2Foutput%2Fsitemap.png?jk=AFshE3XTbG-_6kLu6EYaKIC0P63R8VSsphJU17TUbF7svSc8IcBVskn7pBrF_PUquNnP8EBYEGUNDP99WYeDVRHw5Ae5Ex0dD8oDcNruGDauSD0oQ_5XaWK4Mypt6Ka0qFa8jc-jyIbtGwZYap6gLpGbs3fBxu_bV0bQ5OfOQaL4omhxux8ee0ttnyYT_YP5DHAPehHGFYAvJGPe8BThEMkM5urzSwq4JliIRfz-q9DEXhormRtAX_rPY59DanRoFf2_XECE_KhhKn9t179p8b7_o1Id2JAGyWWCMJY2W6h0kIovTSIuu45Yx62TQU2B_r6nOaQ0JRtq7NszmFOBg2XZEgQPYbY9SWHBKYBSxtiO9T9lC_upUkfPJcTmaP2jQn-wdV5DtDAJPVYKRtPyR9GtmuZO3Jso8P3VSiELqDbpFAVnLVdF3n5Ciy289LlD9GQuVyPWST4YSIiKGzCqj1b5s74Y1dNmCSC6gIM612b1kZDxpooAe-xcVoLNpm_O_3mrBBoK6OZvqJ5kpVRZYiRZVMgfarD866Y7j-ZVFq4oo-PHLCepuRG4AwLoOjqcJvNnKvUv_gWPWSw60aTVYX0U69vnDrffQD_xZnh01Jw4a6WwypOU2q7ei559tiBXptKn9R5vmvPYTQZbH0qXa7MbbtjJNggzYmRxdMksOUHJjhoQ_Bpv2kseK65ZeGo374VzW3N4MBs-ugRADHiheForIvP5qTcOMA5xhFCXzbrwcwmM_iML4y9dzI43LrqdEiuLPVxHpPN7ol0Z0NIWjWFb-Hx74yp1pOOA4YrG31l_nJBgnzHcwEK3MTXecUvHLm79na8oFlkpAgz2GNCwSXPtL0mBtT3ZTHjji6kZFsclZsW1Hy1aPfeZq7SOy8h1Kndr-7NlvwdZMV-zmeRj_LM8A5UN-rxMpo0surWO3swVbNtCRJwpskDzPu2JI0VT2Amu3si_EYsS65H7zX0tfZMD3NGn1ZVMS3KH71djGESwCESgiLh6cTRXRxiy7SmCrGeVn7OpY5Qg7DJkHKx2zAI79NvnYTTfEeoPHlSYbagRNoQsDrLwXsnd3EfQjVmGqCC7uovwaYHNihu_Uj6GFISStKd9&isca=1)

Des détails sur la performance etc peuvent être trouvé sur le lien suivant: https://console.cloud.google.com/storage/browser/test-lab-2srcw859it26q-yphm7cs8hxz3s/web-build_2021-12-22T22:39:02.462Z_1zms/blueline-28-en_US-portrait;tab=objects?authuser=0&prefix=&forceOnObjectsSortingFiltering=false

----------------------------------------------------------------------------------------

### Les sources  

- https://saucelabs.com/blog/can-selenium-be-used-for-mobile-testing
- https://www.guru99.com/introduction-to-selendroid.html
- https://www.youtube.com/watch?v=cZlm9J0C5GA
- https://www.cypress.io/how-it-works/
# Guida Aggiunta Nuovo Applicativo “YourApp” (Scrivania)

Queste istruzioni descrivono i passaggi per integrare un nuovo applicativo embedded chiamato **YourApp** nella Scrivania (`C:\Polizia\AIM4SIE\Scrivania\sifis_mfe-shell`) e nella libreria condivisa `sifis_mfe-library`.

---

## 1. Aggiornare la libreria `sifis`

1. Portarsi in `C:\Polizia\AIM4SIE\Scrivania\sifis_mfe-library`.
2. Aggiornare gli enum condivisi in `projects/sifis/src/lib/utils/constant.ts`:

```ts
export enum PATHS {
  ...,
  YOURAPP = 'your-app',
}

export enum APPS {
  ...,
  YAP = 'YAP',
}
```

3. Applicare eventuali ulteriori modifiche (environment, servizi comuni, ecc.). [NON NECESSARIO IN CASO DI APP STREAMLIT]
4. Buildare la libreria:

```powershell
npx ng build sifis
```

Il comando genera la nuova versione in `dist/sifis/`.

Tale dist sarà utilizzata al passo 2 per il Setup della Scrivania

---

## 2. Setup Scrivania e reinstallazione libreria

Nella repo shell:
Nel caso non funzionasse aggiungere il proxy

Esempio:
npm --proxy http://username:password@proxy.interno.it:8080 install ..\..\Scrivania\sifis_mfe-library\dist\sifis\ --force


```powershell
cd C:\Polizia\AIM4SIE\Scrivania\sifis_mfe-shell
npm install --force [DA FARE SOLO LA PRIMA VOLTA CHE VIENE INIZIALIZZATO IL PROGETTO ANGULAR]
npm uninstall sifis --force
npm install ..\..\Scrivania\sifis_mfe-library\dist\sifis\ --force
```

Questo garantisce che il progetto usi la versione appena buildata della libreria. Assicurati che la CLI Angular (`ng`) sia disponibile nel PATH.

---

## 3. Scaffold modulo/component

Genera modulo e component per l’app `your-app`:

- Nel caso non funzionasse ng anteporre npx (quindi npx ng g ...)
- your-app è il valore delle variabili contenute in PATHS  

```powershell
npx ng g module app-embedded/your-app --route your-app --module app-routing.module
npx ng g component app-embedded/your-app/your-app --skip-tests=false --inline-style=false
```

Se preferisci configurare il routing manualmente, ometti il flag `--route` e aggiungi le rotte a mano.

---

## 4. Configurazione environment

Inserisci l’URL dell’app negli environment (`environment.ts`, `environment.local.ts`, `environment.prod.ts`):

In environment.local.ts mettere:

```ts
embeddedAppUrl: {
  ...,
  yourapp: 'https://localhost:5099', // esempio
},
```
In environment.ts e environment.prod.ts mettere:

embeddedAppUrl: {
  ...,
  yourapp: 'https://10.249.24.175/your-app', // esempio
},



Adatta gli host/port per ogni ambiente (dev/local/prod). Se l’app espone servizi aggiuntivi, valuta di aggiungere proprietà top-level (es. `yourappApi`) per chiarezza.

---

## 5. Componente Angular

`src/app/app-embedded/your-app/your-app/your-app.component.ts`

```ts
import { Component, OnDestroy, OnInit } from '@angular/core';
import { LocaleStorageService, PostMessageEvent, PostMessageHandlerService } from 'sifis';
import { environment } from 'src/environments/environment';


@Component({
  selector: 'app-streamlit-test-app',
  templateUrl: './streamlit-test-app.component.html',
  styleUrls: ['./streamlit-test-app.component.scss']
})
export class StreamlitTestAppComponent implements OnInit , OnDestroy {
  iframeParams = [];
  iframeURL = environment.embeddedAppUrl.streamlittestapp;
  streamlittestappIframeReference: any;
  embeddedAppName = 'STR';
  injectTokenEvent = 'injectTokenEvent';

  constructor(
    private pmHandlerService: PostMessageHandlerService,
    private storage: LocaleStorageService
  ) {}

  ngOnInit(): void {
    this.pmHandlerService.addEventListener(this.handshakeEvent);
  }

  ngOnDestroy(): void {
    this.pmHandlerService.removeEventListener(this.handshakeEvent);
  }

  setIframeReference(reference: any) {
    this.streamlittestappIframeReference = reference;
    this.setReferences();
  }

  setReferences() {
    this.handshakeEvent.iframeReference = this.streamlittestappIframeReference;
  }

  onHandshake = (event: PostMessageEvent) => {
    if (!event?.embeddedAppName) return;
    this.injectToken();
  };

  handshakeEvent: PostMessageEvent = {
    embeddedAppName: this.embeddedAppName,
    eventName: 'handshakeEvent',
    callback: this.onHandshake,
  };

  injectToken() {
    const token = this.storage.getToken();
    this.pmHandlerService.sendPostMessage(
      {
        embeddedAppName: this.embeddedAppName,
        eventName: this.injectTokenEvent,
        payload: { token },
      },
      this.streamlittestappIframeReference?.contentWindow
    );
  }
}
```

Template: src/app/app-embedded/your-app/your-app/your-app.component.html


```html
<!-- src/app/app-embedded/your-app/your-app/your-app.component.html -->
<ng-container *ngIf="iframeURL">
  <app-iframe
    class="yourAppContainer"
    [src]="iframeURL"
    [params]="iframeParams"
    [width]="100"
    [widthUnit]="'%'"
    [height]="98"
    [heightUnit]="'%'"
    (iframeReady)="setIframeReference($event)"
  >
  </app-iframe>
</ng-container>
```

Routing del modulo: src/app/app-embedded/your-app/your-app/your-app-routing.module.ts

```ts
// src/app/app-embedded/your-app/your-app/your-app-routing.module.ts
const routes: Routes = [
  {
    path: '',
    component: YourAppComponent,
    pathMatch: 'full',
    data: {
      key: PATHS.YOURAPP,
      shouldReuse: true,
    },
  },
];
```

Modulo: src/app/app-embedded/your-app/your-app/streamlit-test-app.module.ts

```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

import { YourAppRoutingModule } from './streamlit-test-app-routing.module';
import { YourAppComponent } from './streamlit-test-app/streamlit-test-app.component';
import { RouterModule } from '@angular/router';
import { IframeModule } from 'sifis';

const paths = [
  {
    path: '',
    component: YourAppComponent,
  },
];

@NgModule({
  declarations: [
    YourAppComponent
  ],
  imports: [
    CommonModule,
    YourAppRoutingModule,
    RouterModule.forChild(paths), IframeModule
  ]
})
export class YourAppModule { }
```

---

## 6. Registrazioni condivise

### Routing principale (Scrivania)

`src/app/app-routing.module.ts`

```ts
{
  path: 'your-app',
  loadChildren: () =>
    import('./app-embedded/your-app/your-app.module').then(
      (m) => m.YourAppModule
    ),
  data: { breadcrumb: 'YourApp', app: APPS.YAP },
  canActivate: [AuthGuard],
},
```

### Home

`src/app/features/home/home.component.html`

```html
<app-card
  title="YourApp"
  img="your-app.png"
  url="your-app"
  *ngIf="enabledApps[apps.YAP]"
></app-card>
```

### Breadcrumb

Aggiorna `src/app/features/breadcrumb/breadcrumb.component.ts`:

1. Aggiungi `yourapp = 'your-app'` a `nameApp`.
2. Inserisci `yourapp: Path` nell’oggetto `object`.
3. Gestisci il caso in `navigate` e `compareUrl`.

3.1 Navigate
```
navigate(url) {
...
case nameApp.yourapp:
          this._router.navigate([this.object.yourapp.path!]);
          break;

```

3.2 compareUrl
```
compareUrl(url: string, onClose: boolean): string {
...
 if (this.searchExactSegment(nameApp.yourapp, url)) {
      this.object.yourapp.path = !onClose ? url : '';
      result = 'yourapp';
    }
```




### Route reuse

Se YourApp non deve essere messa in cache, escludi il breadcrumb corrispondente in `CustomRouteReuseStrategy.shouldDetach`.

Non necessario per applicazione Streamlit

### Asset

Salva un’icona `src/assets/your-app.png` e assicurati che il nome coincida con `img` nella card.

---

## 7. Permessi backend

Il payload JWT deve includere `YAP` nell’array `apps` per gli utenti autorizzati; in caso contrario la tile resterà nascosta nonostante l’integrazione frontend.

Non necessario per applicazioni Streamlit

---

## 8. Test locali (Opzionale)

```powershell
npm run start
# opzionale
npm run lint
```

Apri `http://localhost:4200`, effettua il login e verifica:

1. La tile “YourApp” appare solo con `YAP` nel payload.
2. Cliccando sulla tile, il modulo lazy carica l’iframe configurato.
3. Dopo il `handshakeEvent`, l’app riceve il token via `PostMessage`.

---

## 9. Commit (Opzionale)

```powershell
git status
git add src/app app-embedded src/environments ../sifis_mfe-library/...
git commit -m "feat: add YourApp embedded module"
```

Adatta il messaggio secondo le policy del progetto.

## 10. Compilazione 
Questo comando genera la dist da rilasciare in ambiente di produzione/collaudo
npm run build:prod

## 11. Deploy

1. Collegarsi in winscp sulla macchina 10.249.24.175
2. Nella cartella /home/aim4sie/temp cancellare la cartella assets e tutti i files ad esclusione delle altre cartelle
3. Eventualmente valutare di fare il backup dei dati di cui al punto precedente nella cartella /home/aim4sie/backup/FE/data/
4. Copiare tutti i files presenti in C:\Users\tesgi\OneDrive\Desktop\Scrivania\sifis_mfe-shell\dist\shell nella cartella /home/aim4sie/temp
5. collegarsi in ssh aim4sie@10.249.24.175
6. cd /usr/share/nginx/
7. sudo rm -rf html/*
8. sudo cp -r /home/aim4sie/temp/* html/

## 12. Aggiornamento Database
Collegarsi alla macchina 10.249.24.174 
1. ssh sifis@10.249.24.174
2. Accedere al database postgress sudo -u postgres psql
3. Eseguire i comandi di seguito specificati 

```
\c sifis

INSERT INTO udk_tt_applicazioni (sigla_applicazione, nome_applicazione)
VALUES ('STR', 'Streamlittestapp');

INSERT INTO udk_role_apps (sigla_applicazione, id_role, selected, disabled)
VALUES
('STR', 'ROLE_USER', false, false),
('STR', 'ROLE_ADMIN', false, false),
('STR', 'ROLE_SUPERUSER', true, true);

INSERT INTO udk_user_app (matricola_utente, sigla_applicazione)
VALUES ('U999', 'STR');
```
## 13. Modificare la configurazione del webserver
1. Collegarsi in ssh sulla macchina 10.249.24.175
2. sudo nano /etc/nginx/sites-enabled/default
3. Aggiungere il seguente pezzo di codice


```
    # YOURAPP TEST APP. Attenzione la porta deve essere univoca rispetto agli altri applicativi
    location /yourapp {
        proxy_pass http://10.249.24.176:3080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 2G;
    }
```
N.B.
Nel caso l'applicazione non fosse raggiungibile provare a modificare la location aggiungendo o rimuovendo lo / alla fine
oppure il proxy_pass aggiungendo un / alla fine ovvero dopo la porta.

14. DEPLOY APPLICAZIONE
1. Gli applicativi vanno rilasciati sul server 10.249.24.176 nella cartella /home/aim4sie/Projects/
2. Creare un ambiente Conda ad-hoc
3. Lanciare in test l'applicazione con il seguente comando:

```
streamlit run graph_and_fit.py --server.port 3080 --server.address 0.0.0.0 --server.baseUrlPath streamlittestapp --server.enableCORS false --server.enableXsrfProtection false
```
4. Deploy finale 
```
nohup streamlit run graph_and_fit.py --server.port 3080 --server.address 0.0.0.0 --server.baseUrlPath streamlittestapp --server.enableCORS false --server.enableXsrfProtection false > nohup.out 2>&1 &
```
5. Verifica
```
tail -f nohup.out
```

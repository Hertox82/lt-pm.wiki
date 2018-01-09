## Delete Template from Repo

this is an example to delete a template from repo

```typescript
import * as path from 'path';
import {PackageManager, Template} from 'lt-pm';

const cwd = path.resolve(__dirname+'/../test/plugins');      // <- Folder to take the Template Source
const compr = path.resolve(__dirname+'/../test/compressed'); // <- Folder to put Compressed template
const depl = path.resolve(__dirname+'/../test/toDeploy');    // <- Folder to Decompress Template

const pm = new PackageManager(compr,cwd,depl);
//this info passed by third party
const listOfInstalled =[
    new Template('vendor1','nameTemplate','1.0.0')
];

// Passing to PackageManager the list of Installed Plugin
pm.setListTemplateInstalled(listOfInstalled);

// Get the list of avaiable Plugin into the Repo
let listTemplateRepo = pm.getLatestTemplateRepo();

let randomIndex = Math.floor(Math.random() * listTemplateRepo.length);
pm.deleteTemplate(listTemplateRepo[randomIndex]);
listTemplateRepo = pm.getLatestTemplateRepo();
```

[<< Back](https://github.com/Hertox82/lt-pm/wiki/Template)
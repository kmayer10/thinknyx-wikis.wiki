`set weburl=https://35.227.175.194:8443`
`set user=admin`
`set pwd=pwd`
`set component=push-component`

`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createVersion -component "GIT Component" -name 1.0`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% addVersionFiles -component %component% -version 1.0 -base artifact-folder`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createSnapshot createSnapshot.json`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createSnapshotOfEnvironment -environment SIT -application Alpha -name "Snapshot from Environment"`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% getSnapshotVersions -application Alpha -snapshot "Snapshot from Environment"`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% removeVersionFromSnapshot -snapshot "Snapshot from Environment" -application Alpha -version 90fb9143f40c08ce260d4edc9c17f9e177561956 -component "GIT Component"`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% addVersionToSnapshot -application Alpha -component "GIT Component" -snapshot "Snapshot from Environment" -version 1.0`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createComponent`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createSnapshot createSnapshot.json`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% createSnapshotOfEnvironment -environment SIT -application Alpha -name "Snapshot from Environment“`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% getSnapshotVersions -application Alpha -snapshot "Snapshot from Environment“`
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% removeVersionFromSnapshot -snapshot "Snapshot from Environment" -application Alpha -version 90fb9143f40c08ce260d4edc9c17f9e177561956 -component "GIT Component“ `
`udclient.cmd -username %user% -password %pwd% -weburl %weburl% addVersionToSnapshot -application Alpha -component "GIT Component" -snapshot "Snapshot from Environment" -version 1.0`

_**## CreateSnaphot.json**_

> {
>   "application": "Alpha",
>   "description": "Demo Snapshot from Command Line",
>   "name": "Demo-Snapshot",
>   "versions": [
> 	{"GIT Component": "latest"}
>    ]
> }

## _**NewComponent.json**_

> {
>   "name": "IBM-Demo-Component",
>   "description": "New component for command example"
>   }
> }


_**## NewApplication.json**_

> {
>   "name": "Application-Name",
>   "description": "New application for command example",
>   "notificationScheme": "Default Notification Scheme",
>   "enforceCompleteSnapshots": "false"
> }

_**## NewComponent.json**_

> {
>   "name": "Component-Name",
>   "description": "New component for command example"
>   }
> }
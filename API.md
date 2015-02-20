Request
```js
{
"gene": "gene-name",
"patient-ids": ["p0001", "p0003"...]//this will probably just be all the searchable patients
"variant-effects": ["missense","insertion","deletion"...]
"af":{
    "Phenotips":"1",
    "EXAC":"10"
}
}
```
Response
```js
[{
"patientID":"p0001",
"Relevant-Variants":[{variant1},{variant2}]
},
//{patient2},
//etc
]
```
Here is some supplementary information.

## Flowcharts
These are flowcharts of the recommendations made in the application.

### Source Code
```txt
1: "Case-by-case control?"
 │
 ├[Yes] -> No license
 │
 └[No] 2: "Network service is distribution?"
   │
   ├[Yes] -> AGPLv3+
   │
   └[No] 3: "Forbid tivoization?"
     │
     ├[Yes] -> GPLv3+
     │
     └[No] 4: "Forbid closed source?"
       │
       ├[Yes] -> GPLv2+
       │
       └[No] 5: "Forbid closing my source?"
         │
         ├[Yes] -> LGPLv2.1+
         │
         └[No] -> BSD+Patent
```

### Fonts
```txt
1: "Case-by-case control?"
 │
 ├[Yes] -> No license
 │
 └[No] 2: "Forbid modification?"
   │
   ├[Yes] -> Custom license
   │
   └[No] 3: "Require attribution?"
     │
     ├[Yes] -> OFL 1.1
     │
     └[No] CC0 1.0
```

### Other Materials
```txt
1: "Case-by-case control?"
 │
 ├[Yes] -> No license
 │
 └[No] 2: "Forbid commercial use?"
   │
   ├──[Yes] 3A: "Forbid modification?"
   │   │
   │   ├[Yes] CC BY-NC-ND 4.0
   │   │
   │   └[No] 4A: "Copyleft?"
   │     │
   │     ├[Yes] CC BY-NC-SA 4.0
   │     │
   │     └[No] CC BY-NC 4.0
   │
   └[No] 3B: "Forbid modification?"
     │
     ├[Yes] CC BY-ND 4.0
     │
     └[No] 4B: "Copyleft?"
       │
       ├[Yes] CC BY-SA 4.0
       │
       └[No] 5: "Require attribution?"
         │
         ├[Yes] CC BY 4.0
         │
         └[No] CC0 1.0
```
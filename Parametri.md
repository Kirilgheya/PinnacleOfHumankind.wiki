**OtherParameterStuff**

Teoria: **I parametri vanno organizzati in file di .config**

la classe ParametriUtente contiene un oggetto interno **Science** che contiene dei parametri da usare come base / valore di riferimento per i calcoli e i commenti a fianco indicano le unità in cui sono espressi.
Gli altri parametri sono uno scheletro per il sistema di "Comandi" collegati alla tastiera in maniera pseudo personalizzabile. (Keybinds)

Keybind:
> keybind = new Dictionary<char, int>()
> 			{
> 				{ 'q',1 },
> 				{ 'n',2 },
> 				{ 'h',5 }
> 			};

> relatedFunction = new Dictionary<int, Command>()
> 			{
> 				{1,new Commands.ExitCommand() },
> 				{2,new Commands.NewGame() },
> 				{3,new Commands.Options() },
> 				{4,new Commands.LoadGame() },
> 				{5,new Commands.Help() }
> 			};

L'idea alla base è avere due dizionari con i "caratteri" premuti a sinitra e le funzioni eseguite a destra in relazione [0-1 : 1]

_**TODO: espandere / riorganizzare i parametri e le funzionalità**_
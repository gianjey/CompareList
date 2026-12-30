# CompareList

[English](README.md) | **Italiano**

Esempio minimo in C# che confronta due liste di oggetti con LINQ e trova gli elementi presenti in una ma non nell'altra, in entrambe le direzioni.

È un'applicazione console per .NET Framework 4.0. Tutto il codice è in `CompareList/Program.cs`, una quarantina di righe; la soluzione è nel formato di Visual Studio 2013.

![Le due liste e il risultato dei due confronti](docs/img/confronto.png)

## Cosa fa

Il programma crea cinque oggetti `Deposito` (una data e una descrizione) e li distribuisce in due liste:

- `depsDb`: i depositi presenti nel database (`dep1`, `dep2`, `dep3`);
- `depsSiecic`: i depositi presenti nell'altro sistema, chiamato SIECIC nel codice (`dep1` … `dep5`).

Poi calcola le due differenze con `Except`:

```csharp
var dbNotSiecic = depsDb.Except(depsSiecic).ToList();   // nel database ma non nell'altro sistema
var siecicNotDb = depsSiecic.Except(depsDb).ToList();   // nell'altro sistema ma non nel database
```

Il risultato è:

| Lista | Contenuto |
| --- | --- |
| `dbNotSiecic` | vuota |
| `siecicNotDb` | `dep4`, `dep5` |

Il programma non scrive nulla sulla console: le due liste si guardano con il debugger, mettendo un punto di interruzione sull'ultima riga di `Main`.

## Il confronto è per riferimento

`Deposito` non ridefinisce `Equals` e `GetHashCode`, quindi `Except` considera uguali due elementi solo se sono lo stesso oggetto. Due depositi con la stessa data e la stessa descrizione, ma creati separatamente, sono diversi:

- `dep2` e `dep3` hanno gli stessi valori, ma `Except` non li tratta come uguali;
- `dep4` e `dep5` hanno gli stessi valori e compaiono tutti e due in `siecicNotDb`.

Nell'esempio le due liste contengono gli stessi oggetti, quindi il risultato è quello atteso. Con dati letti da due fonti diverse (un database e un servizio esterno) gli oggetti sarebbero sempre distinti e `Except` restituirebbe l'intera lista.

Per confrontare i valori basta aggiungere a `Deposito`:

```csharp
public override bool Equals(object obj)
{
    Deposito altro = obj as Deposito;
    return altro != null && dataDeposito == altro.dataDeposito && descDeposito == altro.descDeposito;
}

public override int GetHashCode()
{
    return dataDeposito.GetHashCode() ^ (descDeposito ?? "").GetHashCode();
}
```

Con questa modifica `siecicNotDb` contiene un solo elemento: `dep4` e `dep5` diventano uguali, e `Except` restituisce ogni valore una volta sola. In alternativa si può lasciare la classe com'è e passare a `Except` un `IEqualityComparer<Deposito>`.

## Compilare ed eseguire

Aprire `CompareList.sln` con Visual Studio e avviare con F5.

Senza Visual Studio, con il compilatore incluso in Windows:

```
cd CompareList
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe Program.cs Properties\AssemblyInfo.cs
Program.exe
```

## Struttura

| Percorso | Contenuto |
| --- | --- |
| `CompareList.sln` | Soluzione di Visual Studio (formato Visual Studio 2013) |
| `CompareList/Program.cs` | `Main` con le due liste e la classe `Deposito` |
| `CompareList/CompareList.csproj` | Progetto console per .NET Framework 4.0 |
| `CompareList/Properties/AssemblyInfo.cs` | Attributi dell'assembly generati da Visual Studio |
| `CompareList/bin/`, `CompareList/obj/`, `.vs/` | File compilati e file di lavoro di Visual Studio rimasti nel repository |
| `docs/img/` | Le due immagini di questa pagina |

## Prove

Il 26 dicembre 2026 il codice è stato compilato con `csc` di .NET Framework 4 ed eseguito: termina senza errori e senza output. I risultati della tabella (0 e 2 elementi) e quello della variante con `Equals` (1 elemento) sono stati misurati su copie di prova del sorgente a cui è stata aggiunta la stampa del numero di elementi.

Il 30 dicembre 2026 la misura è stata ripetuta allo stesso modo, con `csc` di .NET Framework 4, su due copie di `Program.cs` fuori dal repository: `Prova.cs` aggiunge soltanto due righe `Console.WriteLine` con il numero di elementi di ciascuna lista; `ProvaEquals.cs` aggiunge anche `Equals` e `GetHashCode` mostrati sopra. Questo è il loro output:

![Output delle due copie di prova: 0 e 2 elementi per riferimento, 0 e 1 per valore](docs/img/conteggi.png)

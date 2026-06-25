# Εργασία Αλγορίθμων: Σύγκριση Μηχανισμών Cache Replacement

## 1. Εισαγωγή

Σκοπός της εργασίας είναι η υλοποίηση και πειραματική σύγκριση διαφορετικών αλγορίθμων αντικατάστασης αντικειμένων σε cache. Σε ένα σύστημα cache, όταν ένα αντικείμενο ζητείται από το request stream, υπάρχουν δύο πιθανές περιπτώσεις: είτε το αντικείμενο υπάρχει ήδη στην cache, οπότε έχουμε cache hit, είτε δεν υπάρχει, οπότε έχουμε cache miss και πρέπει να αποφασιστεί ποιο αντικείμενο θα απομακρυνθεί αν η cache είναι γεμάτη.

Η επιλογή του αντικειμένου που θα γίνει evict είναι κρίσιμη, επειδή επηρεάζει άμεσα το cache hit rate και τον χρόνο εκτέλεσης. Οι αλγόριθμοι που εξετάζονται χρησιμοποιούν διαφορετικές πληροφορίες από το ιστορικό προσβάσεων. Για παράδειγμα, ο LRU βασίζεται στο πόσο πρόσφατα χρησιμοποιήθηκε ένα αντικείμενο, ο LFU στο πόσο συχνά χρησιμοποιήθηκε, ενώ πιο σύνθετοι αλγόριθμοι, όπως οι LIRS, 2Q και ARC, προσπαθούν να συνδυάσουν recency, frequency και ιστορικό προηγούμενων evictions.

Η εργασία υλοποιείται σε Java. Η επιλογή αυτή έγινε επειδή η Java παρέχει έτοιμες και αξιόπιστες δομές δεδομένων, καλή υποστήριξη για ανάγνωση μεγάλων αρχείων και είναι γλώσσα με την οποία υπάρχει εξοικείωση στην ομάδα. Παρότι η Python είναι συνηθισμένη επιλογή για πειραματικά projects αλγορίθμων, προτιμήθηκε μια απλή Java/Maven δομή, ώστε ο κώδικας να είναι πιο οργανωμένος, ευανάγνωστος και εύκολος στην επέκταση.

## 2. Περιγραφή Προβλήματος

Δίνεται ένα request stream, δηλαδή μια ακολουθία αιτήσεων προς αντικείμενα. Για κάθε αίτηση, ο αντίστοιχος αλγόριθμος cache replacement πρέπει να αποφασίσει αν η αίτηση είναι hit ή miss. Σε περίπτωση miss, αν υπάρχει διαθέσιμος χώρος στην cache, το νέο αντικείμενο εισάγεται. Αν η cache είναι γεμάτη, ο αλγόριθμος επιλέγει ένα υπάρχον αντικείμενο για απομάκρυνση.

Οι αλγόριθμοι που ζητούνται είναι:

- Least Recently Used (LRU)
- Least Frequently Used-k (LFU-k), για `k = 2`
- Least Frequently Used (LFU)
- Belady's Optimal offline ή Furthest-in-the-Future (OPT / FF)
- Least Recently-Frequently Used (LRFU), για δύο ή τρεις μη ακραίες τιμές του `lambda`
- Low Inter-reference Recency Set (LIRS)
- 2Q
- Adaptive Replacement Cache (ARC)

Για κάθε αλγόριθμο πρέπει να υπολογιστεί το cache hit rate για διαφορετικά cache capacities και να μετρηθεί ο μέσος χρόνος εκτέλεσης.

## 3. Περιγραφή Δεδομένων

Τα πειράματα εκτελούνται πάνω στα MetaCDN traces από το CMU twemcache workload dataset. Τα αρχεία που χρησιμοποιούνται είναι:

- `meta_rprn.oracleGeneral`
- `meta_rnha.oracleGeneral`
- `meta_reag.oracleGeneral`

Τα traces είναι binary αρχεία και όχι απλά text files. Σύμφωνα με το README του dataset, κάθε request έχει σταθερό μέγεθος 24 bytes και ακολουθεί την παρακάτω δομή:

```c
typedef struct __attribute__((packed)) {
  uint32_t timestamp;
  uint64_t obj_id;
  uint32_t obj_size;
  int64_t next_access_vtime; // -1 if no next access
} request_t;
```

Στην παρούσα εργασία το βασικό πεδίο που χρησιμοποιείται από τους online αλγορίθμους είναι το `obj_id`, επειδή αυτό προσδιορίζει ποιο αντικείμενο ζητείται. Το `timestamp` μπορεί να χρησιμοποιηθεί για ανάλυση χρόνου ή για debugging. Το `obj_size` υπάρχει στο trace, όμως η εκφώνηση ορίζει τα cache capacities ως ποσοστά του πλήθους των distinct objects και όχι ως bytes. Για αυτόν τον λόγο, η cache θεωρείται ότι έχει χωρητικότητα σε αριθμό αντικειμένων. Το `next_access_vtime` είναι ιδιαίτερα χρήσιμο για τον OPT, επειδή δίνει πληροφορία για την επόμενη μελλοντική πρόσβαση ενός αντικειμένου.

## 4. Ορισμός Cache Hit Rate

Το cache hit rate μετρά το ποσοστό των αιτήσεων που εξυπηρετήθηκαν απευθείας από την cache. Αν `hits` είναι το πλήθος των cache hits και `requests` το συνολικό πλήθος αιτήσεων, τότε:

```text
Cache Hit Rate = hits / requests
```

ή σε ποσοστό:

```text
Cache Hit Rate (%) = (hits / requests) * 100
```

Όσο μεγαλύτερο είναι το cache hit rate, τόσο περισσότερες αιτήσεις εξυπηρετούνται χωρίς να χρειάζεται να φορτωθεί ξανά το αντικείμενο από το αρχικό storage ή σύστημα προέλευσης.

## 5. Μεθοδολογία Πειραμάτων

Πριν την εκτέλεση των αλγορίθμων, για κάθε trace πρέπει να υπολογιστεί το πλήθος των distinct objects. Στη συνέχεια, τα cache capacities ορίζονται ως:

- `0.05%` των distinct objects
- `0.5%` των distinct objects
- `1%` των distinct objects
- `5%` των distinct objects
- `10%` των distinct objects

Για κάθε συνδυασμό trace, αλγορίθμου και cache capacity, το πρόγραμμα θα διαβάζει το αντίστοιχο binary trace και θα εκτελεί τον αλγόριθμο replacement. Στο τέλος κάθε εκτέλεσης θα αποθηκεύονται:

- συνολικό πλήθος requests
- πλήθος hits
- πλήθος misses
- cache hit rate
- συνολικός χρόνος εκτέλεσης
- μέσος χρόνος ανά request

Τα αποτελέσματα θα εξαχθούν σε CSV αρχεία, ώστε να χρησιμοποιηθούν για πίνακες και plots.

## 6. Αλγόριθμοι Cache Replacement

Ο ψευδοκώδικας των αλγορίθμων δίνεται σε απλή αγγλική μορφή, ώστε να μοιάζει περισσότερο με κώδικα και να είναι πιο εύκολη η αντιστοίχιση με την Java υλοποίηση.

### 6.1 Least Recently Used (LRU)

Ο LRU είναι ένας από τους πιο κλασικούς αλγορίθμους cache replacement. Η βασική ιδέα είναι ότι όταν χρειάζεται να απομακρυνθεί ένα αντικείμενο από την cache, επιλέγεται εκείνο που χρησιμοποιήθηκε λιγότερο πρόσφατα. Ο αλγόριθμος βασίζεται στην υπόθεση ότι αντικείμενα που χρησιμοποιήθηκαν πρόσφατα έχουν μεγαλύτερη πιθανότητα να ζητηθούν ξανά σύντομα.

#### Δομές Δεδομένων

Για την υλοποίηση του LRU χρησιμοποιείται ένας συνδυασμός από hash table και doubly linked list. Το hash table επιτρέπει έλεγχο ύπαρξης ενός object id στην cache σε `O(1)` μέσο χρόνο. Η doubly linked list κρατά τη σειρά πρόσφατης χρήσης. Η κεφαλή της λίστας αντιστοιχεί στο most recently used αντικείμενο, ενώ η ουρά στο least recently used αντικείμενο.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lru/LruCachePolicy.java
```

Στον κώδικα θα υπάρχει σύντομο σχόλιο στα ελληνικά στο σημείο όπου ένα hit μετακινεί το αντικείμενο στην αρχή της λίστας, επειδή αυτό είναι το βασικό βήμα του LRU.

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId exists in cache:
        hits = hits + 1
        move objectId to front of recency list
    else:
        misses = misses + 1
        if cache is full:
            victim = last object in recencyList
            remove victim from cache
        insert objectId at front of recencyList
```

#### Πολυπλοκότητα

Ο έλεγχος αν ένα αντικείμενο υπάρχει στην cache γίνεται μέσω hash table, άρα έχει μέση πολυπλοκότητα `O(1)`. Η μετακίνηση ενός κόμβου στην αρχή της doubly linked list γίνεται επίσης σε `O(1)`, επειδή έχουμε άμεση αναφορά στον κόμβο από το hash table. Η απομάκρυνση του least recently used αντικειμένου γίνεται από την ουρά της λίστας σε `O(1)`.

Επομένως, η πολυπλοκότητα ανά request είναι `O(1)` κατά μέσο όρο. Η χωρική πολυπλοκότητα είναι `O(C)`, όπου `C` είναι το cache capacity, επειδή αποθηκεύονται το πολύ `C` αντικείμενα και τα αντίστοιχα metadata τους.

### 6.2 Least Frequently Used (LFU)

Ο LFU βασίζεται στη συχνότητα πρόσβασης. Όταν η cache είναι γεμάτη και πρέπει να γίνει eviction, απομακρύνεται το αντικείμενο με το μικρότερο πλήθος προσβάσεων. Η λογική είναι ότι αντικείμενα που έχουν ζητηθεί πολλές φορές στο παρελθόν είναι πιο πιθανό να ξαναζητηθούν.

Ένα πρόβλημα του LFU είναι ότι μπορεί να κρατήσει στην cache αντικείμενα που ήταν δημοφιλή μόνο για ένα μικρό χρονικό διάστημα, αλλά πλέον δεν ζητούνται. Για αυτόν τον λόγο, σε περίπτωση ισοπαλίας στη συχνότητα, χρησιμοποιείται recency tie-breaker: ανάμεσα στα αντικείμενα με την ίδια ελάχιστη συχνότητα, απομακρύνεται το λιγότερο πρόσφατα χρησιμοποιημένο.

#### Δομές Δεδομένων

Μια πρακτική υλοποίηση LFU μπορεί να χρησιμοποιήσει:

- hash table από `objectId` σε metadata
- hash table από `frequency` σε λίστα αντικειμένων με αυτή τη συχνότητα
- μεταβλητή `minFrequency`, ώστε να γνωρίζουμε γρήγορα τη μικρότερη συχνότητα που υπάρχει στην cache

Κάθε φορά που ένα αντικείμενο γίνεται hit, η συχνότητά του αυξάνεται κατά 1 και μετακινείται από τη λίστα της παλιάς συχνότητας στη λίστα της νέας συχνότητας.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lfu/LfuCachePolicy.java
```

Στον κώδικα θα υπάρχει σύντομο σχόλιο στο σημείο ενημέρωσης της συχνότητας, επειδή εκεί φαίνεται καθαρά η βασική διαφορά του LFU από τον LRU.

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId exists in cache:
        hits = hits + 1
        oldFreq = frequency[objectId]
        remove objectId from frequencyList[oldFreq]
        frequency[objectId] = oldFreq + 1
        add objectId to frequencyList[oldFreq + 1] as most recent
        if frequencyList[minFrequency] is empty:
            minFrequency = minFrequency + 1
    else:
        misses = misses + 1
        if cache is full:
            victim = least recent object from frequencyList[minFrequency]
            remove victim from cache
        frequency[objectId] = 1
        add objectId to frequencyList[1]
        minFrequency = 1
```

#### Πολυπλοκότητα

Με τη χρήση hash tables και linked lists ανά frequency, οι βασικές λειτουργίες μπορούν να γίνουν σε `O(1)` μέσο χρόνο. Ο έλεγχος ύπαρξης είναι `O(1)`, η ενημέρωση συχνότητας είναι `O(1)`, και η επιλογή victim γίνεται από τη λίστα της `minFrequency`, επίσης σε `O(1)`.

Η χωρική πολυπλοκότητα είναι `O(C)`, όπου `C` είναι το cache capacity. Αποθηκεύονται τα αντικείμενα της cache, η συχνότητά τους και οι λίστες που ομαδοποιούν αντικείμενα με ίδια frequency.

### 6.3 Least Frequently Used-k (LFU-k), με k = 2

Ο LFU-k είναι παραλλαγή της frequency-based λογικής. Αντί να βασίζεται απλώς στο συνολικό πλήθος προσβάσεων, κρατά ιστορικό των τελευταίων `k` προσβάσεων για κάθε αντικείμενο. Στην εργασία χρησιμοποιείται `k = 2`, άρα για κάθε αντικείμενο μας ενδιαφέρουν οι δύο πιο πρόσφατες προσβάσεις του.

Η βασική ιδέα είναι ότι ένα αντικείμενο που έχει ζητηθεί τουλάχιστον δύο φορές έχει ισχυρότερη ένδειξη επαναχρησιμοποίησης από ένα αντικείμενο που εμφανίστηκε μόνο μία φορά. Έτσι, ο LFU-2 προστατεύει περισσότερο αντικείμενα που έχουν αποδείξει επαναλαμβανόμενη χρήση, ενώ αντικείμενα που εμφανίζονται μόνο μία φορά είναι πιο εύκολο να απομακρυνθούν.

#### Δομές Δεδομένων

Για την υλοποίηση του LFU-2 μπορούν να χρησιμοποιηθούν:

- hash table από `objectId` σε metadata
- για κάθε αντικείμενο, μικρή ουρά ή πίνακας που κρατά μέχρι δύο timestamps προσβάσεων
- priority queue ή ordered set για την επιλογή victim με βάση τη δεύτερη πιο πρόσφατη πρόσβαση

Στην πιο απλή και καθαρή υλοποίηση, κάθε metadata αντικειμένου κρατά:

- `lastAccess`
- `secondLastAccess`
- `accessCount`

Για αντικείμενα με λιγότερες από δύο προσβάσεις, η προτεραιότητα eviction θεωρείται χαμηλότερη από αντικείμενα που έχουν ήδη δεύτερη πρόσβαση.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lfu2/Lfu2CachePolicy.java
```

Στον κώδικα θα υπάρχει σχόλιο στο σημείο όπου ενημερώνονται τα δύο τελευταία access positions, επειδή αυτό είναι το σημείο που υλοποιεί το `k = 2`.

#### Ψευδοκώδικας

```text
function access(objectId, position):
    if objectId exists in cache:
        hits = hits + 1
        updateAccessHistory(objectId, position)
        update object priority
    else:
        misses = misses + 1
        if cache is full:
            victim = object with oldest secondLastAccess
            if some objects have fewer than 2 accesses:
                prefer the least recent among them
            remove victim from cache
        insert objectId with current position as first access
```

#### Πολυπλοκότητα

Αν χρησιμοποιηθεί priority queue για την επιλογή victim, η ενημέρωση της προτεραιότητας ενός αντικειμένου κοστίζει `O(log C)`, όπου `C` είναι το cache capacity. Ο έλεγχος ύπαρξης μέσω hash table παραμένει `O(1)` μέσος χρόνος, αλλά η διατήρηση σωστής σειράς eviction απαιτεί ενημέρωση στην priority queue.

Άρα η πολυπλοκότητα ανά request είναι `O(log C)` για την υλοποίηση με priority queue. Η χωρική πολυπλοκότητα είναι `O(C)`, επειδή αποθηκεύονται μόνο metadata για τα αντικείμενα που βρίσκονται στην cache.

## 7. Πειραματικά Αποτελέσματα

### 7.1 Distinct Objects ανά Trace

| Trace | Distinct objects |
| --- | ---: |
| `meta_rprn.oracleGeneral` | TODO |
| `meta_rnha.oracleGeneral` | TODO |
| `meta_reag.oracleGeneral` | TODO |

### 7.2 Cache Capacities

| Trace | 0.05% | 0.5% | 1% | 5% | 10% |
| --- | ---: | ---: | ---: | ---: | ---: |
| `meta_rprn.oracleGeneral` | TODO | TODO | TODO | TODO | TODO |
| `meta_rnha.oracleGeneral` | TODO | TODO | TODO | TODO | TODO |
| `meta_reag.oracleGeneral` | TODO | TODO | TODO | TODO | TODO |

### 7.3 Cache Hit Rate

Τα παρακάτω αποτελέσματα θα συμπληρωθούν μετά την εκτέλεση των πειραμάτων.

| Algorithm | Trace | Capacity | Hit rate |
| --- | --- | ---: | ---: |
| LRU | TODO | TODO | TODO |
| LFU | TODO | TODO | TODO |
| LFU-2 | TODO | TODO | TODO |
| OPT | TODO | TODO | TODO |
| LRFU | TODO | TODO | TODO |
| LIRS | TODO | TODO | TODO |
| 2Q | TODO | TODO | TODO |
| ARC | TODO | TODO | TODO |

### 7.4 Χρόνος Εκτέλεσης

Τα plots του μέσου χρόνου εκτέλεσης θα προστεθούν μετά τη δημιουργία των CSV αποτελεσμάτων.

```text
TODO: reports/figures/execution-time-by-algorithm.png
TODO: reports/figures/hit-rate-by-capacity.png
```

## 8. Σύγκριση Αλγορίθμων

Η τελική σύγκριση θα βασιστεί στα πειραματικά αποτελέσματα. Αναμένεται ότι ο OPT θα λειτουργήσει ως άνω φράγμα απόδοσης, επειδή γνωρίζει μελλοντικές προσβάσεις. Οι online αλγόριθμοι, όπως LRU, LFU, LIRS, 2Q και ARC, δεν έχουν πρόσβαση στο μέλλον και βασίζονται αποκλειστικά στο παρελθόν του request stream.

```text
TODO: Να συμπληρωθεί μετά τα πειράματα.
```

## 9. Συμπεράσματα

```text
TODO: Να συμπληρωθεί μετά τα πειράματα.
```

## 10. Βιβλιογραφία και Πηγές

- CMU twemcache workload dataset README, trace format: https://ftp.pdl.cmu.edu/pub/datasets/twemcacheWorkload/cacheDatasets/README
- MetaCDN dataset index: https://ftp.pdl.cmu.edu/pub/datasets/twemcacheWorkload/cacheDatasets/metaCDN/
- Theodore Johnson, Dennis Shasha, "2Q: A Low Overhead High Performance Buffer Management Replacement Algorithm", VLDB 1994: https://www.vldb.org/conf/1994/P439.PDF
- Song Jiang, Xiaodong Zhang, "LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy to Improve Buffer Cache Performance", ACM SIGMETRICS 2002: https://dl.acm.org/doi/10.1145/511399.511340
- Donghee Lee et al., "LRFU: A Spectrum of Policies that Subsumes the Least Recently Used and Least Frequently Used Policies", IEEE Transactions on Computers, 2001: https://ieeexplore.ieee.org/document/970573
- Nimrod Megiddo, Dharmendra S. Modha, "ARC: A Self-Tuning, Low Overhead Replacement Cache", FAST 2003 / IEEE: https://ieeexplore.ieee.org/document/1297303

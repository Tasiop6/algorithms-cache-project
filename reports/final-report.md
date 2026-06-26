# Εργασία Αλγορίθμων: Σύγκριση Μηχανισμών Cache Replacement

## 1. Εισαγωγή

Σκοπός της εργασίας είναι η υλοποίηση και πειραματική σύγκριση διαφορετικών αλγορίθμων αντικατάστασης αντικειμένων σε cache. Σε ένα σύστημα cache, όταν ένα αντικείμενο ζητείται από το request stream, υπάρχουν δύο πιθανές περιπτώσεις: είτε το αντικείμενο υπάρχει ήδη στην cache, οπότε έχουμε cache hit, είτε δεν υπάρχει, οπότε έχουμε cache miss και πρέπει να αποφασιστεί ποιο αντικείμενο θα απομακρυνθεί αν η cache είναι γεμάτη.

Η επιλογή του αντικειμένου που θα γίνει evict είναι κρίσιμη, επειδή επηρεάζει άμεσα το cache hit rate και τον χρόνο εκτέλεσης. Οι αλγόριθμοι που εξετάζονται χρησιμοποιούν διαφορετικές πληροφορίες από το ιστορικό προσβάσεων. Για παράδειγμα, ο LRU βασίζεται στο πόσο πρόσφατα χρησιμοποιήθηκε ένα αντικείμενο, ο LFU στο πόσο συχνά χρησιμοποιήθηκε, ενώ πιο σύνθετοι αλγόριθμοι, όπως οι LIRS, 2Q και ARC, προσπαθούν να συνδυάσουν recency, frequency και ιστορικό προηγούμενων evictions.

Η εργασία υλοποιείται σε Java. Η επιλογή αυτή έγινε επειδή η Java παρέχει έτοιμες και αξιόπιστες δομές δεδομένων, καλή υποστήριξη για ανάγνωση μεγάλων αρχείων και είναι γλώσσα με την οποία υπάρχει εξοικείωση στην ομάδα. Παρότι η Python είναι συνηθισμένη επιλογή για πειραματικά projects αλγορίθμων, προτιμήθηκε μια απλή Java/Maven δομή, ώστε ο κώδικας να είναι πιο οργανωμένος, ευανάγνωστος και εύκολος στην επέκταση.

Στην ανάλυση των αλγορίθμων δίνεται κυρίως η χρονική πολυπλοκότητα, επειδή αυτή ήταν και το βασικό αντικείμενο του μαθήματος. Χρησιμοποιούμε `n` για το συνολικό πλήθος των requests ενός trace και `C` για το cache capacity. Επειδή όμως οι αλγόριθμοι cache replacement βασίζονται σε δομές δεδομένων που κρατούν αντικείμενα και metadata στη μνήμη, αναφέρεται σύντομα και η χωρική πολυπλοκότητα.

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

Πηγή για το dataset και τη μορφή των records: CMU twemcache workload dataset README.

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

Η περιγραφή του LRU βασίζεται στη γενική θεωρία των cache replacement policies και στην ιδέα ότι η cache διατηρεί σειρά πρόσφατης χρήσης. Για την Java υλοποίηση μπορεί να χρησιμοποιηθεί είτε δική μας doubly linked list είτε το `LinkedHashMap` με access-order, το οποίο υποστηρίζει σειρά με βάση την τελευταία πρόσβαση και είναι κατάλληλο για LRU caches.

#### Δομές Δεδομένων

Για την υλοποίηση του LRU χρησιμοποιείται ένας συνδυασμός από hash table και doubly linked list. Το hash table επιτρέπει έλεγχο ύπαρξης ενός object id στην cache σε `O(1)` μέσο χρόνο. Η doubly linked list κρατά τη σειρά πρόσφατης χρήσης. Η κεφαλή της λίστας αντιστοιχεί στο most recently used αντικείμενο, ενώ η ουρά στο least recently used αντικείμενο.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lru/LruCachePolicy.java
```

Στον κώδικα θα υπάρχει σύντομο σχόλιο στα ελληνικά στο σημείο όπου ένα hit μετακινεί το αντικείμενο στην αρχή της λίστας, επειδή αυτό είναι το βασικό βήμα του LRU.

Πηγές για αυτό το section:

- Cache replacement policies - περιγραφή LRU.
- Java `LinkedHashMap` documentation - access-order maps και `removeEldestEntry`.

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

Χρονική πολυπλοκότητα: Για κάθε request, ο έλεγχος αν το αντικείμενο υπάρχει στην cache γίνεται με hash table σε `O(1)` μέσο χρόνο. Αν έχουμε hit, η μετακίνηση του αντικειμένου στην αρχή της doubly linked list γίνεται επίσης σε `O(1)`. Αν έχουμε miss και χρειάζεται eviction, η απομάκρυνση του least recently used αντικειμένου γίνεται από την ουρά της λίστας σε `O(1)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(1)` και για `n` requests είναι `O(n)`.

Χωρική πολυπλοκότητα: Ο LRU αποθηκεύει το πολύ `C` αντικείμενα και τα αντίστοιχα nodes/metadata τους. Άρα η χωρική πολυπλοκότητα είναι `O(C)`.

### 6.2 Least Frequently Used (LFU)

Ο LFU βασίζεται στη συχνότητα πρόσβασης. Όταν η cache είναι γεμάτη και πρέπει να γίνει eviction, απομακρύνεται το αντικείμενο με το μικρότερο πλήθος προσβάσεων. Η λογική είναι ότι αντικείμενα που έχουν ζητηθεί πολλές φορές στο παρελθόν είναι πιο πιθανό να ξαναζητηθούν.

Ένα πρόβλημα του LFU είναι ότι μπορεί να κρατήσει στην cache αντικείμενα που ήταν δημοφιλή μόνο για ένα μικρό χρονικό διάστημα, αλλά πλέον δεν ζητούνται. Για αυτόν τον λόγο, σε περίπτωση ισοπαλίας στη συχνότητα, χρησιμοποιείται recency tie-breaker: ανάμεσα στα αντικείμενα με την ίδια ελάχιστη συχνότητα, απομακρύνεται το λιγότερο πρόσφατα χρησιμοποιημένο.

Η βασική περιγραφή του LFU βασίζεται στη γενική πολιτική "least frequently used", όπου κάθε αντικείμενο έχει μετρητή προσβάσεων. Για την αποδοτική υλοποίηση με `O(1)` μέσο χρόνο ανά request, χρησιμοποιείται η ιδέα με hash map από αντικείμενα σε metadata και δεύτερο hash map από frequency σε λίστα αντικειμένων.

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

Πηγές για αυτό το section:

- Cache replacement policies - περιγραφή LFU.
- "An O(1) algorithm for implementing the LFU cache eviction scheme" - frequency buckets και metadata ανά αντικείμενο.

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId exists in cache:
        hits = hits + 1
        oldFrequency = frequency[objectId]
        remove objectId from frequencyList[oldFrequency]
        frequency[objectId] = oldFrequency + 1
        add objectId to frequencyList[oldFrequency + 1]

        if frequencyList[minFrequency] has no objects:
            minFrequency = minFrequency + 1
    else:
        misses = misses + 1

        if cache is full:
            victim = least recent object with minFrequency
            remove victim from cache

        frequency[objectId] = 1
        add objectId to frequencyList[1]
        minFrequency = 1
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Με hash tables και linked lists ανά frequency, ο έλεγχος ύπαρξης γίνεται σε `O(1)` μέσο χρόνο. Σε hit, η ενημέρωση της συχνότητας και η μετακίνηση του αντικειμένου στη νέα frequency list γίνονται σε `O(1)`. Σε miss με eviction, το victim βρίσκεται από τη λίστα της `minFrequency`, επίσης σε `O(1)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(1)` και για `n` requests είναι `O(n)`.

Χωρική πολυπλοκότητα: Αποθηκεύονται το πολύ `C` αντικείμενα, η συχνότητά τους και οι λίστες που ομαδοποιούν αντικείμενα με ίδια frequency. Άρα η χωρική πολυπλοκότητα είναι `O(C)`.

### 6.3 Least Frequently Used-k (LFU-k), με k = 2

Ο LFU-k είναι παραλλαγή της frequency-based λογικής. Αντί να βασίζεται απλώς στο συνολικό πλήθος προσβάσεων, κρατά ιστορικό των τελευταίων `k` προσβάσεων για κάθε αντικείμενο. Στην εργασία χρησιμοποιείται `k = 2`, άρα για κάθε αντικείμενο μας ενδιαφέρουν οι δύο πιο πρόσφατες προσβάσεις του.

Η βασική ιδέα είναι ότι ένα αντικείμενο που έχει ζητηθεί τουλάχιστον δύο φορές έχει ισχυρότερη ένδειξη επαναχρησιμοποίησης από ένα αντικείμενο που εμφανίστηκε μόνο μία φορά. Έτσι, ο LFU-2 προστατεύει περισσότερο αντικείμενα που έχουν αποδείξει επαναλαμβανόμενη χρήση, ενώ αντικείμενα που εμφανίζονται μόνο μία φορά είναι πιο εύκολο να απομακρυνθούν.

Σημείωση: στη βιβλιογραφία η πιο γνωστή πολιτική που χρησιμοποιεί ιστορικό των τελευταίων `k` προσβάσεων είναι ο LRU-K. Επειδή η εκφώνηση ζητά LFU-k, στην παρούσα υλοποίηση κρατάμε την ιδέα του μικρού ιστορικού `k = 2` και τη συνδυάζουμε με frequency-based επιλογή victim. Έτσι είναι σαφές τι ακριβώς μετράει και τι απομακρύνει ο αλγόριθμος.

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

Πηγές για αυτό το section:

- Cache replacement policies - γενική αναφορά σε LRU-K και πολιτικές με access history.
- O'Neil, O'Neil, Weikum, "The LRU-K page replacement algorithm" - σχετική πηγή για τη χρήση ιστορικού `k` προσβάσεων.

#### Ψευδοκώδικας

```text
function access(objectId, position):
    if objectId exists in cache:
        hits = hits + 1
        move lastAccess to secondLastAccess
        lastAccess = position
        update object position in priorityQueue
    else:
        misses = misses + 1

        if cache is full:
            if there are objects with only one access:
                victim = least recent object with one access
            else:
                victim = object with oldest secondLastAccess
            remove victim from cache

        insert objectId in cache
        lastAccess = position
        secondLastAccess = empty
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Ο έλεγχος ύπαρξης γίνεται με hash table σε `O(1)` μέσο χρόνο. Όμως, επειδή η επιλογή victim βασίζεται στη σειρά προτεραιότητας των αντικειμένων, η ενημέρωση της priority queue κοστίζει `O(log C)`. Σε miss με eviction, η αφαίρεση του victim από την priority queue κοστίζει επίσης `O(log C)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(log C)` και για `n` requests είναι `O(n log C)`.

Χωρική πολυπλοκότητα: Κρατάμε metadata για μέχρι `C` αντικείμενα, όπως `lastAccess`, `secondLastAccess` και θέση στην priority queue. Άρα η χωρική πολυπλοκότητα είναι `O(C)`.

### 6.4 Belady's Optimal / Furthest-in-the-Future (OPT / FF)

Ο OPT, γνωστός και ως Belady's Optimal ή Furthest-in-the-Future, είναι offline αλγόριθμος. Αυτό σημαίνει ότι δεν λειτουργεί όπως οι online αλγόριθμοι, οι οποίοι βλέπουν μόνο το παρελθόν. Ο OPT θεωρεί ότι γνωρίζει τις μελλοντικές προσβάσεις και, όταν πρέπει να γίνει eviction, απομακρύνει το αντικείμενο που θα ξαναχρησιμοποιηθεί πιο αργά στο μέλλον. Αν κάποιο αντικείμενο δεν θα ξαναχρησιμοποιηθεί ποτέ, τότε αυτό είναι ιδανικό victim.

Στην πράξη ο OPT δεν μπορεί να χρησιμοποιηθεί σε πραγματικό online σύστημα, επειδή απαιτεί γνώση του μέλλοντος. Στην εργασία όμως είναι χρήσιμος ως θεωρητικό άνω όριο, επειδή δείχνει το καλύτερο δυνατό hit rate που θα μπορούσε να πετύχει ένας αλγόριθμος για το συγκεκριμένο trace.

#### Δομές Δεδομένων

Για την υλοποίηση του OPT στα συγκεκριμένα traces μπορούμε να αξιοποιήσουμε το πεδίο `next_access_vtime`. Για κάθε αντικείμενο που βρίσκεται στην cache, κρατάμε την επόμενη γνωστή πρόσβασή του. Έτσι, όταν χρειάζεται eviction, επιλέγουμε το αντικείμενο με τη μεγαλύτερη τιμή `next_access_vtime`, ή κάποιο με τιμή `-1` αν δεν υπάρχει επόμενη πρόσβαση.

Μια πρακτική υλοποίηση μπορεί να χρησιμοποιήσει:

- hash table από `objectId` σε metadata
- priority queue ταξινομημένη με βάση το πιο μακρινό `next_access_vtime`
- ειδικό χειρισμό για `next_access_vtime = -1`

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/opt/OptCachePolicy.java
```

Πηγές για αυτό το section:

- Belady, "A Study of Replacement Algorithms for a Virtual-Storage Computer".
- Cache replacement policies - περιγραφή OPT / MIN.
- CMU trace format, για το πεδίο `next_access_vtime`.

#### Ψευδοκώδικας

```text
function access(objectId, nextAccess):
    if objectId exists in cache:
        hits = hits + 1
        update nextAccess for objectId
    else:
        misses = misses + 1

        if cache is full:
            victim = object with farthest nextAccess
            if some object has no next access:
                victim = that object
            remove victim from cache

        insert objectId with its nextAccess
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Ο έλεγχος ύπαρξης ενός αντικειμένου γίνεται με hash table σε `O(1)` μέσο χρόνο. Η ενημέρωση του `nextAccess` και η διατήρηση της priority queue κοστίζουν `O(log C)`. Όταν υπάρχει miss και η cache είναι γεμάτη, η επιλογή του αντικειμένου που θα χρησιμοποιηθεί πιο αργά στο μέλλον γίνεται μέσω της priority queue σε `O(log C)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(log C)` και για `n` requests είναι `O(n log C)`.

Χωρική πολυπλοκότητα: Αποθηκεύονται μέχρι `C` αντικείμενα και για καθένα κρατάμε το επόμενο access position. Άρα η χωρική πολυπλοκότητα είναι `O(C)`. Αν δεν υπήρχε το πεδίο `next_access_vtime` στο trace και χρειαζόταν να κρατήσουμε όλες τις μελλοντικές προσβάσεις, τότε η μνήμη θα μπορούσε να αυξηθεί σημαντικά.

### 6.5 Least Recently-Frequently Used (LRFU)

Ο LRFU προσπαθεί να συνδυάσει την ιδέα του LRU και του LFU σε έναν ενιαίο μηχανισμό. Αντί να κοιτάει μόνο το πόσο πρόσφατα χρησιμοποιήθηκε ένα αντικείμενο ή μόνο το πόσες φορές χρησιμοποιήθηκε, υπολογίζει μια τιμή προτεραιότητας που επηρεάζεται και από τα δύο. Η παράμετρος `lambda` ελέγχει πόσο γρήγορα "ξεχνιούνται" οι παλιές προσβάσεις.

Για μικρές τιμές του `lambda`, ο αλγόριθμος συμπεριφέρεται πιο κοντά σε LFU, επειδή το παλιό ιστορικό παραμένει σημαντικό για περισσότερο χρόνο. Για μεγαλύτερες τιμές, συμπεριφέρεται πιο κοντά σε LRU, επειδή οι παλιές προσβάσεις χάνουν πιο γρήγορα τη σημασία τους. Στην εργασία θα χρησιμοποιηθούν δύο ή τρεις μη ακραίες τιμές του `lambda`, ώστε να φανεί η διαφορά στη συμπεριφορά.

#### Δομές Δεδομένων

Για κάθε αντικείμενο κρατάμε metadata με:

- την τρέχουσα τιμή προτεραιότητας
- την τελευταία θέση πρόσβασης
- το `objectId`

Για την επιλογή victim μπορεί να χρησιμοποιηθεί priority queue, όπου χαμηλότερη LRFU τιμή σημαίνει μικρότερη προτεραιότητα παραμονής στην cache.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lrfu/LrfuCachePolicy.java
```

Πηγές για αυτό το section:

- Lee et al., "LRFU: A Spectrum of Policies that Subsumes the Least Recently Used and Least Frequently Used Policies".
- Cache replacement policies - αναφορά σε frequency/recency based policies.

#### Ψευδοκώδικας

```text
function access(objectId, position):
    if objectId exists in cache:
        hits = hits + 1
        oldValue = priority[objectId]
        priority[objectId] = decayed oldValue + new access value
        lastAccess[objectId] = position
        update object in priorityQueue
    else:
        misses = misses + 1

        if cache is full:
            victim = object with lowest priority
            remove victim from cache

        insert objectId with initial priority
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Ο έλεγχος ύπαρξης γίνεται με hash table σε `O(1)` μέσο χρόνο. Σε hit, πρέπει να ενημερωθεί η LRFU τιμή του αντικειμένου και να αλλάξει η θέση του στην priority queue, άρα το κόστος είναι `O(log C)`. Σε miss με eviction, η επιλογή του αντικειμένου με τη χαμηλότερη προτεραιότητα γίνεται επίσης σε `O(log C)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(log C)` και για `n` requests είναι `O(n log C)`.

Χωρική πολυπλοκότητα: Κρατάμε μέχρι `C` αντικείμενα και για κάθε αντικείμενο metadata όπως priority value και last access position. Άρα η χωρική πολυπλοκότητα είναι `O(C)`.

### 6.6 Low Inter-reference Recency Set (LIRS)

Ο LIRS χρησιμοποιεί την έννοια του inter-reference recency, δηλαδή πόσες διαφορετικές προσβάσεις μεσολαβούν ανάμεσα σε δύο διαδοχικές προσβάσεις του ίδιου αντικειμένου. Η βασική ιδέα είναι ότι ένα αντικείμενο με μικρό inter-reference recency έχει πιο σταθερή τοπικότητα και άρα αξίζει περισσότερο να παραμείνει στην cache.

Ο αλγόριθμος χωρίζει τα αντικείμενα σε LIR και HIR. Τα LIR αντικείμενα θεωρούνται πιο σημαντικά και προστατεύονται περισσότερο, ενώ τα HIR είναι υποψήφια για eviction. Έτσι, ο LIRS προσπαθεί να αποφύγει ένα μειονέκτημα του LRU, όπου μια μεγάλη σειριακή σάρωση μπορεί να διώξει χρήσιμα αντικείμενα από την cache.

#### Δομές Δεδομένων

Η κλασική υλοποίηση του LIRS χρησιμοποιεί:

- stack `S`, που κρατά ιστορικό πρόσφατης πρόσβασης για LIR και HIR αντικείμενα
- queue `Q`, που κρατά τα resident HIR αντικείμενα
- hash table από `objectId` σε metadata
- κατάσταση αντικειμένου: `LIR`, `resident HIR`, ή `non-resident HIR`

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/lirs/LirsCachePolicy.java
```

Πηγές για αυτό το section:

- Jiang, Zhang, "LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy to Improve Buffer Cache Performance".
- Cache replacement policies - περιγραφή LIRS.

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId is resident in cache:
        hits = hits + 1
        move objectId to top of stack S

        if objectId is HIR:
            promote objectId to LIR
            demote bottom LIR object to HIR
            move demoted object to queue Q
    else:
        misses = misses + 1

        if cache is full:
            victim = oldest resident HIR object in queue Q
            remove victim from cache

        insert objectId as resident HIR
        add objectId to stack S and queue Q

    prune non-needed objects from bottom of stack S
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Με hash table, ο έλεγχος ύπαρξης γίνεται σε `O(1)` μέσο χρόνο. Οι μετακινήσεις στο stack `S` και στο queue `Q` μπορούν επίσης να γίνουν σε `O(1)` αν χρησιμοποιηθούν linked structures με άμεσες αναφορές στους κόμβους. Το pruning του stack μπορεί σε μία συγκεκριμένη πρόσβαση να αφαιρέσει περισσότερα από ένα στοιχεία, όμως κάθε στοιχείο αφαιρείται περιορισμένες φορές συνολικά. Για αυτό η amortized χρονική πολυπλοκότητα ανά request είναι `O(1)` και για `n` requests είναι `O(n)`.

Χωρική πολυπλοκότητα: Ο LIRS κρατά τα resident αντικείμενα της cache και επιπλέον metadata για non-resident HIR αντικείμενα. Για τα resident αντικείμενα ο χώρος είναι `O(C)`, ενώ το history metadata πρέπει να περιορίζεται πρακτικά ώστε να μη μεγαλώνει ανεξέλεγκτα.

### 6.7 2Q

Ο 2Q είναι αλγόριθμος που προσπαθεί να βελτιώσει τον LRU χωρίς πολύ μεγάλο overhead. Η βασική ιδέα είναι ότι δεν πρέπει κάθε αντικείμενο να μπαίνει αμέσως στην κύρια LRU cache με πλήρη προστασία. Αντίθετα, τα αντικείμενα περνούν πρώτα από μια ουρά για πρόσφατα αντικείμενα. Αν ξαναζητηθούν, τότε θεωρούνται πιο χρήσιμα και προωθούνται στην κύρια cache.

Με αυτόν τον τρόπο, ο 2Q αντιμετωπίζει καλύτερα περιπτώσεις όπου πολλά αντικείμενα εμφανίζονται μία μόνο φορά, επειδή αυτά δεν καταλαμβάνουν εύκολα χώρο στην κύρια protected περιοχή.

#### Δομές Δεδομένων

Η κλασική ιδέα του 2Q χρησιμοποιεί:

- `A1in`: queue για αντικείμενα που μπήκαν πρόσφατα στην cache
- `A1out`: ghost queue για αντικείμενα που έφυγαν από το `A1in`
- `Am`: κύρια LRU queue για αντικείμενα που έχουν ξαναχρησιμοποιηθεί
- hash tables για γρήγορο έλεγχο ύπαρξης

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/twoq/TwoQCachePolicy.java
```

Πηγές για αυτό το section:

- Johnson, Shasha, "2Q: A Low Overhead High Performance Buffer Management Replacement Algorithm".

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId exists in Am:
        hits = hits + 1
        move objectId to front of Am
    else if objectId exists in A1in:
        hits = hits + 1
    else:
        misses = misses + 1

        if objectId exists in A1out:
            remove objectId from A1out
            insert objectId in Am
        else:
            insert objectId in A1in

        if cache has too many resident objects:
            if A1in is too large:
                victim = oldest object in A1in
                move victim to A1out
            else:
                victim = oldest object in Am
                remove victim from cache
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Με hash tables, ο έλεγχος αν ένα αντικείμενο βρίσκεται σε `A1in`, `A1out` ή `Am` γίνεται σε `O(1)` μέσο χρόνο. Οι μετακινήσεις ανάμεσα στις ουρές και τα evictions από το τέλος μιας queue γίνονται επίσης σε `O(1)`. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(1)` και για `n` requests είναι `O(n)`.

Χωρική πολυπλοκότητα: Τα resident αντικείμενα είναι μέχρι `C`, άρα χρειάζονται `O(C)` χώρο. Η ghost queue `A1out` κρατά επιπλέον ιστορικό από αντικείμενα που έχουν φύγει, οπότε στην πράξη πρέπει να έχει όριο μεγέθους.

### 6.8 Adaptive Replacement Cache (ARC)

Ο ARC είναι αλγόριθμος που προσαρμόζεται δυναμικά ανάμεσα σε recency και frequency. Χρησιμοποιεί δύο κύριες λίστες για resident αντικείμενα και δύο ghost lists για αντικείμενα που έχουν απομακρυνθεί πρόσφατα. Με βάση τα hits στις ghost lists, ο αλγόριθμος αλλάζει το μέγεθος της περιοχής που αφιερώνεται σε πρόσφατα αντικείμενα και σε συχνά αντικείμενα.

Η βασική διαφορά από πιο απλούς αλγορίθμους είναι ότι ο ARC δεν χρειάζεται να ορίσουμε χειροκίνητα σταθερή αναλογία ανάμεσα σε recency και frequency. Αν το workload δείχνει ότι τα πρόσφατα αντικείμενα είναι πιο σημαντικά, αυξάνει την αντίστοιχη περιοχή. Αν δείχνει ότι τα συχνά αντικείμενα είναι πιο σημαντικά, προσαρμόζεται προς αυτή την κατεύθυνση.

#### Δομές Δεδομένων

Ο ARC χρησιμοποιεί τέσσερις λίστες:

- `T1`: πρόσφατα resident αντικείμενα
- `T2`: συχνά resident αντικείμενα
- `B1`: ghost list για αντικείμενα που έφυγαν από το `T1`
- `B2`: ghost list για αντικείμενα που έφυγαν από το `T2`

Επίσης χρησιμοποιείται μια παράμετρος `p`, η οποία προσαρμόζει το επιθυμητό μέγεθος του `T1`.

Σύνδεση με κώδικα:

```text
TODO: src/main/java/gr/uth/ece216/cacheproject/policy/arc/ArcCachePolicy.java
```

Πηγές για αυτό το section:

- Megiddo, Modha, "ARC: A Self-Tuning, Low Overhead Replacement Cache".
- Cache replacement policies - περιγραφή ARC.

#### Ψευδοκώδικας

```text
function access(objectId):
    if objectId exists in T1 or T2:
        hits = hits + 1
        move objectId to front of T2
    else:
        misses = misses + 1

        if objectId exists in B1:
            increase p
            replace()
            move objectId to T2
        else if objectId exists in B2:
            decrease p
            replace()
            move objectId to T2
        else:
            if cache is full:
                replace()
            insert objectId in T1

function replace():
    if T1 is too large:
        victim = oldest object in T1
        move victim to B1
    else:
        victim = oldest object in T2
        move victim to B2
```

#### Πολυπλοκότητα

Χρονική πολυπλοκότητα: Με hash tables, ο έλεγχος ύπαρξης σε `T1`, `T2`, `B1` ή `B2` γίνεται σε `O(1)` μέσο χρόνο. Οι μετακινήσεις ανάμεσα στις λίστες και η επιλογή victim από το τέλος μιας λίστας γίνονται επίσης σε `O(1)`. Η προσαρμογή της παραμέτρου `p` είναι αριθμητική ενημέρωση σταθερού χρόνου. Άρα η χρονική πολυπλοκότητα ανά request είναι `O(1)` και για `n` requests είναι `O(n)`.

Χωρική πολυπλοκότητα: Τα resident αντικείμενα στις `T1` και `T2` είναι μέχρι `C`, άρα χρειάζονται `O(C)` χώρο. Οι ghost lists `B1` και `B2` κρατούν επιπλέον ιστορικό, συνήθως με συνολικό όριο ανάλογο του `C`, οπότε η χωρική πολυπλοκότητα παραμένει `O(C)` όταν τα όρια τηρούνται.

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
- Cache replacement policies, γενικές περιγραφές LRU, LFU, OPT, LIRS, ARC: https://en.wikipedia.org/wiki/Cache_replacement_policies
- Java `LinkedHashMap` documentation, access-order και LRU-style usage: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html
- Dhruv Matani, Ketan Shah, Anirban Mitra, "An O(1) algorithm for implementing the LFU cache eviction scheme": https://arxiv.org/abs/2110.11602
- Elizabeth J. O'Neil, Patrick E. O'Neil, Gerhard Weikum, "The LRU-K page replacement algorithm for database disk buffering", ACM SIGMOD 1993: https://doi.org/10.1145/170035.170081
- Theodore Johnson, Dennis Shasha, "2Q: A Low Overhead High Performance Buffer Management Replacement Algorithm", VLDB 1994: https://www.vldb.org/conf/1994/P439.PDF
- Song Jiang, Xiaodong Zhang, "LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy to Improve Buffer Cache Performance", ACM SIGMETRICS 2002: https://dl.acm.org/doi/10.1145/511399.511340
- Donghee Lee et al., "LRFU: A Spectrum of Policies that Subsumes the Least Recently Used and Least Frequently Used Policies", IEEE Transactions on Computers, 2001: https://ieeexplore.ieee.org/document/970573
- Nimrod Megiddo, Dharmendra S. Modha, "ARC: A Self-Tuning, Low Overhead Replacement Cache", FAST 2003 / IEEE: https://ieeexplore.ieee.org/document/1297303

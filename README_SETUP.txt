ΣΤΟΧΟΣ 1.0 — ΔΩΡΕΑΝ ΔΗΜΟΣΙΑ WEB ΕΚΔΟΣΗ (10/12/2026)

ΠΡΟΣΟΧΗ: Το πακέτο διανομής περιλαμβάνει αλλαγές σε frontend, Firestore Rules
και Firebase Function. Δεν αρκεί μόνο το Netlify deploy.

1. ΑΝΤΙΓΡΑΦΟ ΑΣΦΑΛΕΙΑΣ
   Φύλαξε το προηγούμενο checkpoint και αντίγραφο των τωρινών αρχείων.
   Μην ανεβάζεις .env, μυστικά Stripe, service account keys, node_modules ή .git.

2. ΔΩΡΕΑΝ ΛΕΙΤΟΥΡΓΙΑ 1.0
   Όλοι οι συνδεδεμένοι χρήστες έχουν απεριόριστα τεστ και εκμάθηση δωρεάν.
   ΔΕΝ γίνονται νέες αγορές ούτε στο browser ούτε από createStripeCheckout.
   Στο backend παραμένει το Stripe Sandbox για την εξυπηρέτηση παλαιών
   δοκιμαστικών συνδρομών και την ασφαλή διαγραφή λογαριασμών.
   Οι ρυθμίσεις τιμών Premium παραμένουν για ΜΕΛΛΟΝΤΙΚΗ έκδοση.
   Ο legacy μετρητής started ΔΕΝ αυξάνεται στη δωρεάν έκδοση,
   ενώ τα αποτελέσματα και τα συνολικά στατιστικά συνεχίζουν να αποθηκεύονται.
   Αν αργότερα ενεργοποιηθούν πληρωμές, οι public-free σημαίες πρέπει να
   αλλάξουν μαζί σε script.js, firebase-auth.js, firestore.rules και
   functions/index.js. Μην αλλάξεις μόνο την εμφάνιση.

3. ΚΡΙΣΙΜΗ ΣΕΙΡΑ ΔΗΜΟΣΙΕΥΣΗΣ
   Βεβαιώσου ότι έχεις επιλέξει το project stoxos-asep.
   α) Αντικατέστησε τα αρχεία που παρέχονται στην παράδοση.
   β) Από τον κύριο φάκελο του project:
        firebase deploy --only firestore:rules
        firebase deploy --only functions:billing:createStripeCheckout
      (Αν η CLI δεν αναγνωρίζει codebase: firebase deploy --only functions)
   γ) Μόνο όταν τα δύο βήματα ολοκληρωθούν, κάνε Git commit/push για
      αυτόματη δημοσίευση του frontend στο Netlify.
   δ) Επιβεβαίωσε το deployment στο https://asep2027quiz.netlify.app/

   Εάν δημοσιευτεί πρώτα το frontend, οι νέες δωρεάν ολοκληρώσεις μετά το
   5ο τεστ ενδέχεται να απορριφθούν από τους ΠΑΛΙΟΥΣ Firestore Rules.

4. APP CHECK
   Η εφαρμογή αρχικοποιεί reCAPTCHA Enterprise στον δημόσιο host.
   ΜΗΝ ενεργοποιήσεις ακόμα Enforce σε Firestore ή Functions χωρίς νέο έλεγχο
   των πρόσφατων μετρήσεων Verified. Η χρήση localhost γίνεται μόνο για
   ανάπτυξη χωρίς App Check. Για production QA κάνε τεστ στον Netlify host.

5. ΔΟΚΙΜΕΣ ΜΕΤΑ ΤΟ DEPLOY
   - Google login/logout και επίσκεψη ως επισκέπτης.
   - Δωρεάν πρόσβαση: σε χρήστη με 5 παλιές ολοκληρώσεις να ξεκινά
     και να αποθηκεύει νέο τεστ, χωρίς αλλαγή του started counter.
   - Δοκιμή ενός τεστ γνώσεων και ενός επαγωγικού (7,18,25).
   - Σε 18 επαγωγικές: 24 λεπτά όταν επιλεγεί χρονόμετρο.
   - Ιστορικό 10 ανά σελίδα, έως 50 πρόσφατα αποτελέσματα.
   - Συγκεντρωτική πρόοδος παραμένει όταν αφαιρεθεί παλιό αποτέλεσμα.
   - Σελίδα πακέτου: 0€, χωρίς κουμπιά αγοράς.
   - Τα callable Checkout να απορρίπτουν νέες αγορές (failed-precondition).
   - Απλή πρόσβαση και εμφάνιση privacy/terms/support/delete-account.
   - Διαγραφή ΔΟΚΙΜΑΣΤΙΚΟΥ λογαριασμού μόνο, και έλεγχος backend.
   - App Check > APIs: επαλήθευση πρόσφατων αιτημάτων (χωρίς Enforce).

6. ΕΠΙΚΟΙΝΩΝΙΑ ΚΑΙ ΝΟΜΙΚΑ
   Υπεύθυνος: Χορέβας Αλέξανδρος, Κατερίνη, Ελλάδα.
   Υποστήριξη: ac.masterdesign@gmail.com
   Η δωρεάν v1.0 δεν προσφέρει πραγματικές χρεώσεις.
   Πριν ενεργοποιηθούν πληρωμές ή Google Play χρειάζονται οι αντίστοιχες
   εμπορικές/φορολογικές διαδικασίες, έλεγχος νομικών κειμένων και νέα
   end-to-end δοκιμή παραγωγής.

7. BACKEND
   Οι Functions βρίσκονται στον φάκελο functions και στην europe-west1.
   Προϋποθέσεις: Firebase CLI, Node.js 22, Firebase project Blaze.
   Το functions/index.js είναι το αρχείο εισόδου (βλ. functions/package.json).
   Τα STRIPE_SECRET_KEY και STRIPE_WEBHOOK_SECRET παραμένουν μόνο σε
   Firebase Secrets, όχι στον κώδικα.
   Η trimResultsHistory έχει ήδη δημοσιευθεί και δεν αλλάζει εδώ.
   Firestore TTL accountDeletionLocks.expiresAt έχει επιβεβαιωθεί στο Firebase.


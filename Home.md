Welcome to the uni-project wiki!

Für die Leute die mit lokaler Datenbank in Xampp arbeiten: Nach dem Datenbank-Import muss das Passwort wie folgt in der datei db.php geändert werden. Sonst gibt's keine Verbindung.

$this->pw = 'VPndxSf4IbW1SxNi'; //alt
$this->pw = ''; //neu

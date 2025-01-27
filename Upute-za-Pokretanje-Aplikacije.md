# Upute za pokretanje aplikacije

### 📋 **Preduvjeti**
- Java 17 ([Download](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html))
- Node.js (ako postoji React frontend, [Download](https://nodejs.org/))
- IDE (npr. IntelliJ, VSCode) ili može primjerice terminal cmd, bash, wsl i analogne metode

**Postavljanje vašeg projekta**
1. **Klonirajte repozitorij**  
   ```bash
   (https://github.com/VedranLekic/ProjektR-MLWAP)

2. **Otvorite projekt u IDE-u (Eclipse ili InteliJ)**  
   - Uvoz kao **Gradle/Java projekt**

3. **Konfiguracija (opcionalno)**  
   - Ažurirajte podatke u `/src/main/resources/application.properties` ako želite promijeniti:
     ```properties
     spring.security.user.name=Vedran    # Korisničko ime
     spring.security.user.password=Nardev # Lozinka
     server.port=8080                    # Port aplikacije
     ```

---

### ▶ **Pokretanje Backenda (Spring Boot)**
1. **Preko Gradle-a (terminal)**  
   ```bash
   ./gradlew bootRun

### ▶ Osnovni HardBoot Način koji mi koristimo**
> Importajte gradle projekt u vaš IDE (Eclipse, IntelliJ, VScode)
> Pokrenite u datoteci com.projektER\ProjektErApplication.java aplikaciju ili samo stisnite gumb run
> Aplikacija će biti dostupna na vratima (portu) http://localhost:8080
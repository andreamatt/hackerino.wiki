## NOTE

Anzichè `git pull` , usare `git pull --rebase` 
Usare `git rebase branch_1`  nel `branch_2` **solo se** ci si trova in uno dei seguenti casi:

- non esiste  `branch_2`  remoto (non è mai stato pushato)
- `branch_2`  viene eliminato subito dopo (tipo release, feature finita, hotfix)
- il remoto esiste, ma sei l' **unico** a lavorarci. **NB:** poi dovrai pushare con `git push branch_2 --force`



## DEVELOP

### Risolvere un bug:
1. Aggiornare develop  `git pull --rebase`
2. fare dei commit
3. `git pull --rebase`
4. `git push`

### Implementare una feature:
1. Aggiornare develop (`git checkout develop`,  `git pull --rebase`)

2. Create branch per la feature: `git checkout -b nome_feature`

3. fare dei commit sulla feature.

4. **SE** (non necessario) si vuole aggiornare la feature rispetto a develop (durante lo 	sviluppo della feature):

  - aggiornare develop
  - `git checkout nome_feature`
  - `git merge develop`

5. Se si vuole pushare il branch feature (**NON NECESSARIO E PURE BRUTTO**):

   ```bash
   # La prima volta
   git push -u origin nome_feature
   # Successivi push
   git push
   ```

6. Finita la feature:
  - Aggiornare develop
  - Fare rebase rispetto a develop
    ```bash
    git checkout nome_feature
    git rebase -i develop
    ```
  - fare squashing / drop / rename etc, finire il rebase

  - Applicare merge a develop

    ```bash
    git checkout develop
    git pull --rebase
    git merge --ff-only nome_feature
    git push
    ```

  - cancellare branch remoto: Da github

  - cancellare branch locale
    `git branch -d nome_feature`

  - aggiornare la lista di branch remoti
    `git remote update origin --prune`



## RELEASE

Dopo un po di feature, si è pronti per una release
1. creare branch release/x.y da develop, pusharlo al remoto

   ```bash
   git checkout develop
   git checkout -b release/x.y
   git push -u origin release/x.y
   ```

2. **PARTITA LA RELEASE, LE FEATURE SONO QUESTE** (*cit: Abramo Lincolno Kontroto*).

3. Fare commit di bug fixing, pulizia codice etc sulla release.

4. Merge su master (NON Fast-Forward): 

   ```bash
   git checkout master
   git pull --rebase
   git merge release/x.y --no-ff -m "Release x.y"
   git push
   ```

5. Aggiungere Release tag:

   ```bash
   git tag -a vx.y -m "Release x.y"
   git push origin vx.y
   ```

6. Merge su develop (NON FF):

   ```bash
   git checkout develop
   git pull --rebase
   git merge release/x.y --no-ff -m "Release x.y"
   git push
   ```

7. Cancellare branch release: `git branch -d release/x.y` , rimuovere branch remoto (da github)



## MASTER:

**NON COMMITTARE MAI DIRETTAMENTE QUA**

#### Come fare hotfix:

**Durante la fase di _RELEASE_ non si fanno _HOTFIX_**

1. creare branch hotfix x.y.z: 

   ```bash
   git checkout master
   git checkout -b hotfix/x.y.z
   git push -u origin hotfix/x.y.z
   ```

  2. fixare bug...

3. Merge su master

   ```bash
   git checkout master
   git pull --rebase
   git merge --no-ff hotfix/x.y.z -m "Hotfix x.y.z, fixato ...."
   git push
   ```

4. Aggiungere **TAG**:

   ```bash
   git tag -a vx.y.z -m "Hotfix x.y.z"
   git push origin vx.y.z
   ```

5. Merge su develop

   ```bash
   git checkout develop
   git pull --rebase
   git merge --no-ff hotfix/x.y.z -m "Hotfix x.y.z, fixato ...."
   git push
   ```

6. rimuovere il branch hotfix: `git branch -d hotfix/x.y.z`, rimuovere il remoto da github
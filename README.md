# Skillwill First Push
სასწავლო რეპოზიტორიუმი.
შეხვედრა 8: Clone, Fetch და Pull 

სავარჯიშო 2 — Git ბრძანებები
| ამოცანა / სიტუაცია | სწორი Git ბრძანება |
| :--- | :--- |
| დააკლონეთ რეპოზიტორი `<URL>` ახალ საქაღალდეში სახელით `team-app` | `git clone <URL> team-app` |
| ჩამოტვირთეთ GitHub-ის სიახლეები ისე, რომ ლოკალური ფაილები არ შეიცვალოს | `git fetch` (ან `git fetch origin`) |
| შეადარეთ თქვენი ლოკალური `main` ტოტი დისტანციურ `origin/main`-ს | `git diff main origin/main` |
| ჩამოტვირთეთ და მაშინვე გააერთიანეთ GitHub-ის ახალი კომიტები მიმდინარე ტოტში | `git pull` |
| შეამოწმეთ, ჩამორჩება თუ არა თქვენი ტოტი `origin/main`-ს (`behind`) | `git status` |

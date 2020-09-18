Under 2020 har SND och SUNET drivit ett gemensamt projekt i syfte att:

1. producera en referensimplementation av metadata-manifests API:et baserat på S3-baserad lagring
2. integrera metadata-manifests (MM) API:et i DORIS

Den första versionen kommer uppfylla följande behov:

1. Det går att skapa lagringsobjekt (mappas till buckets i S3) på Sunets lagringstjänst som exponeras via MM
2. Lagringsobjekt skapas med grundmetadata som inneåller användarinformation (owner, publisher) som kopplas till Swamid-identiteter via eppn
3. Det finns en instans av en metadata-index server (MI) som indexerar alla lagringsobjekt som skapas i (2)
4. MI indexerar attribut som finns i manifestet bla owner, publisher
5. Doris anropar MI för att lista alla lagringsobjekt associerat med inloggad användare
6. Doris anropar MM för att plocka fram metadata om lagringsobjekt inklusive objektlista
7. Doris anropar MM för att låsa lagringsobjekt för publicering
8. MM kan returnera access-länkar för lagringsobjekt

På backlog i nästa steg

* Doris kan skicka metadata till lagringsobjekt via MM
* Auktorisationsmodell på användarnivå
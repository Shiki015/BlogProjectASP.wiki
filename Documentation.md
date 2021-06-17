## Blog 

Kada korisnik prvi put pristupi Blogu/Portalu, moze samo da se uloguje ili registruje. Prilikom registracije korisnik mora da unese i svoju slikukoja ce se koristiti kroz celu aplikaciju, u bilo kom ternutku korisnik moze da azurira svoj "profil". Nakon sto se korisnik uloguje na aplikaciju moze da pregleda sve postove, pregled postova moze da obavi i preko kategorija, jer svaki post pripada nekoj kategoriji. Korisnik moze da ostavi komentar na odredjeni post, kao i komentar na komentar (podkomentar), takodje ima u funcionalnost da oznaci da li mu se post svidja ili ne svidja, korisnik moze da kreira svoj post. Korisnik takodje moze da obrise svoj kometar ili post i svaki korisnik ima mogucnost da kontaktira administratora/autora aplikacije. Za laksu pretragu korisniku je omogucena i pretraga po raznim kriterijumima, kao paginacija i odabir broja zapisa po stranici.


 Sve ovo sto smo nabrajali do sada spadaju u osnove funkcionalsti korisnika, napredne funckionalnosti ima Admin aplikacije koji za razliku od korisinka moze da obrise svaki komentar/post/kategoriju  takodje i da edituje podatke o svakom korisniku ili postu, kategoriji, komentaru, ali ne moze da menja sifru korisnika.


Aplikacija zapisuje svaku akciju (logovanje, dodavanje, brisanje, editovanje..) u bazu podataka, bilo da je akcija izvrsena od strane admina ili obicnog korisnika. 


Aplikacija sadrzi : AutoMapper, EasyEncription, FluentValidator, Swagger, JwtBearer



## Endpoints

Lista svih endpointa i njihov ID. Obican korisnik ima pravo samo na endpointe sa '+', dok admina ima pravo na ednpointe sa '+' i '-'.
EfGetUsersQuery -



15. EfRegisterUserCommand +

16. EfUpdateUserCommandPersonal +

17. EfGetUsersFrontQuery +

18. EfGetOneUserFrontQuery +

19. EfGetCategoriesQuery +

23. EfGetPostsQuery +

24. EfGetOnePostQuery +

25. EfAddPostCommand +

26. EfUpdatePostCommand +

28. EfAddVoteCommand +

29. EfAddCommentCommand +

30. EfUpdateCommentPersonalComment +

32. EfDeleteCommentPersonalCommand +

33. ContactCommand +

10. EfGetOneUserQuery -

11. EfGetOneUserQuery -

12. EfAddUserCommand -

13. EfUpdateUserCommand -

14. EfDeleteUserCommand -

20. EfAddCategoryCommand -

21. EfUpdateCategoryCommand -

22. EfDeleteCategoryCommand -

27. EfDeletePostCommand -

31. EfDeleteCommentCommand -

34. EfGetLogQuest -

35. EfGetLogExceptionQuery -







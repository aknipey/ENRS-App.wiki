# Total Hours: 92h 10m

**29/1** - First day of coding. Made this repo, created a react app, made a file drop of tool for Chem and Sample files, made a download file tool to get the resulting csv. Did lots of research into how the app should be laid out such that it is easy to use and actually works. Decided to make the entire app in the frontend, substituting speed of operation for speed of development. Beginning to understand the process. Found information of the format of the input data on the ESDAT website. (6h 30m)
![Screenshot 2024-01-30 015709](https://github.com/aknipey/ENRS-App/assets/134905175/42a27ebb-1148-485d-9a25-536ea95d10d6)


**2/2** - Created a better layout, and allocated a space for the standard selection. Added an app bar, and a button for tool information. Further research into how the standards work, and found a page on ESDAT that shows the standards. (3 h 10 m)
![Screenshot 2024-02-19 112119](https://github.com/aknipey/ENRS-App/assets/134905175/06c0b222-634e-4d74-a0f3-967aea4b25d9)

**14/2** - Day 1 of copying out the standards into constant files. About 24 different chemicals took me 30 minutes, and also have to be careful as not to make a mistake. Very slow. There are 97 different standards that this tool will need to have, with an average of about 70 chemicals. That's going to be about 141 **HOURS** of very tedious copying out data into constants. There has to be a better way to do this, I might look into a scraper to see if i can cut down the unnecessary $3807 of tedious copying. (2 h)

**17/2** - I've just began to build a JS web scraper to scrape https://online.esdat.net/EnvironmentalStandards. I don't know how legal this is, but the information is publically available and website scraping is generally protected by law if its not behind a paywall. Also there is a risk of anti-scraping measures being used on the website that may prevent the data being collected. I've decided to use a powerful JS library to scrape instead of python as I am more familiar with the syntax. (3 h 30m)

**18/2** - Developed a mostly working scraper. The repo is here: https://github.com/aknipey/ESDAT_Scraper. Very frustrating to code as this is the first time doing asynchronous coding. Still probably have some edge cases to work out, but very pleased as this was developed maybe 4 times faster than I thought it would be. (6 h 20m)

**19/2** - Wrote 24000 lines of constants with the help of the scraper. Now all the data has been input. (7 h 0m)

**21/2** - Made an accordian dropdown tool, and a system to reference the standard such that they can be selected. (4h 20m)
![Screenshot 2024-02-21 235008](https://github.com/aknipey/ENRS-App/assets/134905175/19cea776-b7e4-44b0-b77e-f8f26669e7d6)

**11/3** - Implemented the logic for the comparison. Still need to have downloadable results. (3h 10m)
![Screenshot 2024-03-11 234831](https://github.com/aknipey/ENRS-App/assets/134905175/fadee375-5763-4d8f-9c68-62055d0e2b38)

**12/3** - Working build. Downloadable XLSX file with formatting!. (3h 50m)
![Screenshot 2024-03-13 014110](https://github.com/aknipey/ENRS-App/assets/134905175/2afc4242-4198-4e38-ae00-56f2971359f7)

**13/3** - Pretty much only excel formatting left. Made the interface more useable, and added more descriptive comments. (4h 20m)
![Screenshot 2024-03-13 194959](https://github.com/aknipey/ENRS-App/assets/134905175/ba9077cb-7ba9-492b-bbc1-76020e7a29ad)
![Screenshot 2024-03-13 195047](https://github.com/aknipey/ENRS-App/assets/134905175/bb942969-5c11-4c27-9f11-dfd72af58286)

**11/5** - Researched more ways to make a usable excel document. Seems pretty difficult to do in the front end but figured out that with some file manipulation I can use a template file. Talked with Rohan and got a template amongst other files. (4h 20m)

**23/5** - Added the option to quick selected multiple standards at once. Also had an in depth discussion with Rohan about how the tool needs to be used, and what he wants to do from here with regards to the tables. (3h 10m)

**24/5** - Added colouring to the standards. (2h 10m)
![Screenshot 2024-05-24 163146](https://github.com/aknipey/ENRS-App/assets/134905175/0d0f80bf-586e-4627-9d07-ac87e40f7de8)

**28/5** - Big chat with Rohan outlining the future plans for tables. Added an expand / collapse all button. Re-ordered criteria. Added new criteria. Added a better quick-select method that makes individual tables. (4h 30m)
![Screenshot 2024-05-29 004715](https://github.com/aknipey/ENRS-App/assets/134905175/f1384006-4e30-4791-8027-8df81f540000)

**29/5** - Added all new quick selects. Added quick select screening for Sample types eg soil or marine water. Came up with a list of aesthetic improvements, and a process for procedurally generating tables. (3h 30m)

![Screenshot 2024-05-30 001333](https://github.com/aknipey/ENRS-App/assets/134905175/20d95c03-9bc6-404d-9355-fb5f38904380)

**1/6** - Simplified process down to one button and set out the worksheets. (2h 0m)

**2/6** - Began procedurally generating the table. Can reliable generate the top headings. Added a 18000 line map to get from chemCode to chemName quickly. (5h 40m)
![Screenshot 2024-06-02 233712](https://github.com/aknipey/ENRS-App/assets/134905175/151e4f32-43fe-4375-92ac-f40a2e83151a)

**3/6** - Overhauled how the colours and names are stored so that the table can be created more easily. Very slow process. (2h 10m)

**4/6** - Began the table generation of the standards. Also had small structural tweaks. (4h 0m)

![Screenshot 2024-06-05 013936](https://github.com/aknipey/ENRS-App/assets/134905175/4877c97a-0dcc-46f3-8e4b-b4b8b3431ad5)

**5/6** - Completed the generation of the standards. Also able to generate the LORs and the Headings for the data. Still need to figure out how to do the data, will need a phone call with Rohan. Added new standards. Added a safety check for inputting the incorrect file. Changed the way that EC is done in the samples. (7h 10m)

![Screenshot 2024-06-05 234209](https://github.com/aknipey/ENRS-App/assets/134905175/ff6ce7ac-172d-486d-878e-c569db68c6a4)
![Screenshot 2024-06-05 234144](https://github.com/aknipey/ENRS-App/assets/134905175/5656c5b7-67c1-43c4-a26a-44290e4db60b)
![Screenshot 2024-06-05 202012](https://github.com/aknipey/ENRS-App/assets/134905175/cc651063-7886-4e41-855d-4d18e433502b)

**6/9** - Started up work again! Updated dependencies to current versions. Begun work on the input of data. Begun the process of cleaning up the code about units as it is messy and not maintainable. (6h 20m)
![Screenshot 2024-09-07 011837](https://github.com/user-attachments/assets/1af02e69-06e8-4f1d-9d51-888e0533632b)


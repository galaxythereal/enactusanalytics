# Enactus Menoufia Analytics Hub

A dashboard for Enactus Menoufia's recruitment applications. After signing in, the team can
filter applicants and see them by gender, academic year, committee and faculty, follow the
application timeline, and open any applicant's details (contact, academic information,
skills, links and answers).

The data stays in Google Sheets: a Google Apps Script web app (`Code.gs`: `getApplicants`,
`calculateStats`) serves it to the page. No applicant data is stored in this repository.

Related: [enactus](https://github.com/galaxythereal/enactus) is the recruitment site the
applications come from.

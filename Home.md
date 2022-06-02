Welcome to the TalysLib wiki!

This library is developed to automate routine operations with the [Talys](https://tendl.web.psi.ch/tendl_2019/talys.html)  code and use it for fast retrieving of the calculated nuclear reaction characteristics and/or nuclear structure data from the Talys database. Usage of the [ROOT](https://root.cern) provides various abilities in data visualization and evaluation. The nuclear model parameters could be adjusted to the experimental data sets using MINUIT package.   

Features:
Easy calculations connected with nuclear characteristics like:
Q value for reaction:
`Nucleus d("2H"), t("3H"), n("n"), a("4He");
double Q=d.Mass+t.Mass-n.Mass-a.Mass;`
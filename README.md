# Academic Time Machine

![Subjects · Course folders  /  Outlines · Compare syllabi  /  Books and notes · Find a reference](.github/images/guide.svg)

[NUCES AI Hub](https://nucesai.vercel.app/)

Browse FAST-NUCES course materials by subject. Check the course code, semester, and instructor on each handout because different offerings can use different syllabi.

## Find material

| Goal | Starting point |
| --- | --- |
| Understand degree requirements | [BS Computer Science program details](----%20Books%20%26%20Notes%20----/BS%28CS%29%20-%20Program%20Details.pdf) |
| Compare course coverage | [Course outlines](----%20Course%20Outlines%20----/) |
| Find longer reading | [Books and notes](----%20Books%20%26%20Notes%20----/) |
| Browse a subject | [Computer Networks](Computer%20Networks/) · [Advanced Programming](Advanced%20Programming/) · [Artificial Intelligence](Artificial%20Intelligence/) |

For one document, open its file page and download the raw file. The full archive spans many courses.

## Try one exam pair

Open the [Spring 2020 data structures final](Data%20Structures/Finals/DS%20Final%20Spring%202020/DS%20Final%20Spring%202020.pdf). Write down the tree or table after each operation before comparing it with the [solution for the same sitting](Data%20Structures/Finals/DS%20Final%20Spring%202020/DS%20Final%20Sol%20Spring%202020.pdf).

## Download one subject

For an entire subject, use a sparse checkout from a terminal with Git installed.

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/aliabdullah-se/Academic-Time-Machine.git
cd Academic-Time-Machine
git sparse-checkout set "Data Structures"
```

The [Formal Methods assignment](Formal%20Methods/Spring%202025/Assignment/) retains the brief and solution. Install ZWord 3.3 separately if required by your course.

## Contribute material

Identify the subject, semester and assessment type. Share only material you have permission to redistribute. Check scans for student IDs and personal details before opening a pull request.

## Additional resources
- **FAST CFD**: [Link](https://drive.google.com/drive/folders/1_tUnBKHRtlCKnC_D5VFCmQ5cCFTCHW8x)
- **General Resources**: [Link](https://drive.google.com/drive/u/0/folders/12yztqUjjvhwgcgSIqxUODJbaYtavi6HX)
- **Wondar Site:** [Link](https://www.wondar.site/)

---

## Acknowledgements

Special thanks to the following individuals for their contributions to the **Academic Time Machine** repository:

- [@syedmalimustafa](https://www.linkedin.com/in/syedmalimustafa) - SDE@ Amazon
- [@raza-h](https://www.linkedin.com/in/razah1214/) - SE @ Dubizzle Labs
- [@Hassaan-T075](https://github.com/Hassaan-T075)
- [@saimali1124](https://www.linkedin.com/in/saim-ali-cs/) - SE @ GoSaaS
- [@Mahd67](https://www.linkedin.com/in/mahd-tariq-51b7b6236/) - SE @ Careem
- [@Huzaifa-fh](https://www.linkedin.com/in/huzaifa-faheem-17891623a/) - SE @ Techlogix

Their involvement and efforts have significantly enhanced the quality and breadth of this resource.

---

Forked from [saleha-muzammil/Academic-Time-Machine](https://github.com/saleha-muzammil/Academic-Time-Machine).

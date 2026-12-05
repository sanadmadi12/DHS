---
layout: single
title: "Assignment 3: LLM-Assisted Modeling of Spatial Data"
date: 2026-11-29
---

**Completed by: Sanad Madi and Khadija Juana Ali**

# LLM-Assisted Modeling of Spatial Data

## 1. Introduction: The Source, the Place and the Time

What happens when you ask two LLMs to read a city directory from 1943? In this project, we worked with nine pages of the Ypsilanti City Directory from 1943. We gave the same pages and prompt to ChatGPT and Claude and asked them to turn each person into a data row and find their coordinates. Diving into GeoAI territory, we then mapped the datasets together to compare them. As we gained exposure to this fairly new field, which integrates geography and AI methodologies to analyze spatial data, we assessed its efficacy and ethics. Through this assignment, we wanted to examine how different LLM-assisted data extraction and geocoding approaches affect the representation and interpretation of historical spatial data.


## 2. The Data Source, Page Selection and Modelling

We chose the [Ypsilanti City Directory of 1943](https://archive.org/details/ypsilanti_city_directory_1943/mode/2up) as our data source. Ypsilanti is a city and college town located along the Huron River in Washtenaw County, Michigan, United States. We accessed the directory through the Internet Archive website, where it is part of the Ypsilanti Historical Society collection.

We chose this directory because, compared to other available sources, it had clearer fonts and more readable scanned pages, which we expected to improve OCR quality and LLM data extraction accuracy. Moreover, choosing an English-language source eliminated an additional layer of translation processing. We selected nine consecutive pages (222–230) without targeting any specific content, providing 387 individual entries. However, due to the alphabetical organization of the directory, the selected pages may not be representative of the entire city.

The directory provides a wide range of information about its residents, including names, marital status, occupations, employers, and residential addresses. What surprised us was the level of detail available in a printed directory from 1943, particularly information about spouses and specific workplace branches. We selected 15 features for each entry, represented by the column headings in the table below. These features allow us to explore the relationship between people's economic activities and living arrangements and visualize their spatial patterns on a map.

<div style="width:100%; overflow-x:auto; margin:20px 0;">
  <table style="width:100%; min-width:1100px; border-collapse:collapse; font-size:0.8em; text-align:center;">
    <thead>
      <tr style="background-color:#f2f2f2;">
        <th style="padding:10px; border:1px solid #ccc;">First Name</th>
        <th style="padding:10px; border:1px solid #ccc;">Last Name</th>
        <th style="padding:10px; border:1px solid #ccc;">Spouse Name</th>
        <th style="padding:10px; border:1px solid #ccc;">Marital Status</th>
        <th style="padding:10px; border:1px solid #ccc;">Occupation</th>
        <th style="padding:10px; border:1px solid #ccc;">Employer</th>
        <th style="padding:10px; border:1px solid #ccc;">Workplace Branch</th>
        <th style="padding:10px; border:1px solid #ccc;">Residence Type</th>
        <th style="padding:10px; border:1px solid #ccc;">Street No.</th>
        <th style="padding:10px; border:1px solid #ccc;">Street Name</th>
        <th style="padding:10px; border:1px solid #ccc;">Apt No.</th>
        <th style="padding:10px; border:1px solid #ccc;">Full Address</th>
        <th style="padding:10px; border:1px solid #ccc;">Source Page</th>
        <th style="padding:10px; border:1px solid #ccc;">Latitude</th>
        <th style="padding:10px; border:1px solid #ccc;">Longitude</th>
      </tr>
    </thead>
    <tbody>
      <tr style="height:35px;">
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
        <td style="border:1px solid #ccc;">&nbsp;</td>
      </tr>
    </tbody>
  </table>
</div>

<p style="text-align: center; font-size: 0.85em; color: gray;">
  Table 1: The 15 predefined features used to model the data extracted from the 1943 Ypsilanti City Directory.
</p>

For our data modeling approach, we organized the information into tabular data, where each row represents an individual and each column represents a specific attribute. We then used two LLMs, ChatGPT and Claude, to interpret the scanned pages, extract the relevant information, and populate the table. After creating the table, we further modeled the data by incorporating geographic coordinates and visualizing it on an interactive map.

One of the most interesting patterns we noticed in the directory pages was the 115 people employed by Ford Motor Company. They made up nearly half (45%) of the 256 people with a listed employer in Claude's dataset. [Novak (2023)](https://commons.emich.edu/context/books/article/1011/filename/1/type/additional/viewcontent/A_Century_of_Cars.pdf) outlines the history of Ford Motor Company in Ypsilanti, which was one of many Michigan towns where Ford had its small factories. Our directory comes from 1943, at the height of WWII, when the work at Ford was also at its peak and they built multiple generators and starters for airplanes and warmaking machines. Most of the Ford workers in our pages (92 of 115) worked at the Willow Run bomber plant, while 9 worked at Ford's Ypsilanti generator plant.





## 3. LLM-Assisted Data Extraction

Both LLMs were provided with screenshots of the same nine pages and asked to populate the table using the same 15 predefined features, with the prompt design discussed further below. ChatGPT identified 387 residents across 290 distinct addresses and populated most of the available information. However, due to connection limitations with external geocoding services, it was unable to provide latitude and longitude. This required an additional layer of data processing using the EZ Geocode extension in Google Sheets. The resulting coordinates were then fed back into ChatGPT and merged with the original dataset without modifying the other information, producing a final CSV file with coordinates for 257 residents, ready for further processing and visualization on a map.

As for Claude, the model was also able to identify 387 individual residents across 284 distinct addresses and populate the available information, including the last two columns, latitude and longitude. Unlike ChatGPT, Claude was able to provide geographic coordinates for the identified locations without the need for an external geocoder, producing a dataset with geographic coordinates from the start. This removed an additional layer of data processing, which may have contributed to a higher number of populated data rows, with coordinates available for 380 residents compared to ChatGPT's 257. ChatGPT combined with EZ Geocode achieved a geocoding completion rate of 66.4%, with 257 geocoded entries and 130 without coordinates, compared to Claude's 98.2%, with 380 geocoded entries and only 7 without coordinates. Lastly, every step was double-checked for both models. For instance, one entry from every two pages was manually extracted and compared against both LLM-generated tables to verify data extraction accuracy.


## 4. Direct versus Inferred Data

While much of the data was directly communicated in the directory, some information required interpretation of abbreviations, codes, and incomplete entries. We made assumptions about the meaning of compressed codes within the entries. For residence types, the directory relied on typing either "h" or "r" before house numbers. We assumed "h" identified householders, and "r" identified residents/roomers. In the case of spouses and marital status, married men had the names of their spouses in parentheses next to their name, while married women listed in the directory had "Mrs" next to their names. Individuals without either of these were left blank, since the directory does not say if they are single, and they were marked as widowed if "wid" was typed next to the name of the spouse in parentheses. Women generally did not have their spouses' names listed in parentheses, except in entries identifying them as widowed. The LLM also made many of these judgements and assumptions when it came to the address column. Some addresses were incomplete, and the LLM would cross-reference with other family members at the same address, and then use whichever address was the most complete. These interpretations highlight how data modeling involves not only extracting information but also making decisions that influence the final dataset and its interpretation.


## 5. Prompting

Our team "engineered" one prompt to try on Claude and ChatGPT, and then analysed its differing results. Claude used one prompt and completed the entire task at hand, including the geocoding, while ChatGPT needed follow-up prompts. The prompt was simple and used colloquial language. We gave Claude/ChatGPT the assignment brief/description and screenshots of pages 222-230 of the 1943 Ypsilanti City Directory. We asked the LLMs to read each entry carefully and turn every resident into a row in a table with the aforementioned headers of tabular data. We encouraged the AI to focus on accuracy over speed and to leave out details that a person did not have. We also asked it to find the latitude and longitude of each address so the data could be mapped. Claude did this itself using the US Census geocoder and OpenStreetMap, while ChatGPT could not, so we had to use the EZ Geocode extension. The follow-up prompts for ChatGPT were mainly focused on overcoming its geocoding limitations and merging the externally generated coordinates with the original dataset.


## 6. Automation Quality, Cleaning, Geocoding and Posit Cloud

Overall, automation was efficient in extracting and organizing the data, reducing manual work. However, data cleaning was necessary to maintain consistent naming, ensure one value per cell, leave missing information blank, and handle fractional street numbers like 18½, reflecting the principles discussed in Data Organization in Spreadsheets.

Geocoding presented additional challenges due to historical street names, changes in street numbering, and missing N/S directions. Given that the directory dates back to 1943, geocoding accuracy may have been affected by locations being renamed, demolished, or combined into a single property over time.

For the visualization, we reused the Assignment 2 code in Posit Cloud, following the same approach of overlaying multiple datasets on a single interactive map. The code was adjusted to read the correctly named CSV files and display ChatGPT's points in black and Claude's in orange, reflecting their respective theme colors to simplify visualization. The popups displayed our selected features, with names anonymized and missing attributes labeled “Not recorded” to distinguish missing information from zero values. Only entries without usable geographic coordinates were excluded from the map. Overlapping points were slightly offset without modifying their original coordinates, allowing individual entries from both datasets to remain visible and accessible. The map was created using Leaflet in R and exported as a standalone HTML file.

### Interactive Map

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/Maps/interactive_map.html' | relative_url }}"
    title="Interactive map of the 1943 Ypsilanti City Directory"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>

<p style="text-align: center; font-size: 0.85em; color: gray;">
  Figure 1: Interactive Leaflet map comparing the spatial datasets extracted by ChatGPT (black) and Claude (orange) from the 1943 Ypsilanti City Directory, with two independently selectable layers.
</p>


## 7. Disadvantages, How the Data Shapes Its Use, and Ethics

There are multiple ethical concerns raised in the GeoAI community when presented with the option to feed a city’s directory data into an LLM. One of the issues that comes up may be the privacy of people in said directory. [Gao et al. (2023)](https://doi.org/10.1201/9781003308423) define privacy as the right that individuals hold over their information and the way that this information is accessed and shared. While city directories, such as the Ypsilanti City Directory (1943), are mostly public information, these people may have never given their consent for this information to be widely available and used, especially since laws at the time were different. However, in this exercise, we did anonymize the individuals whose information we used, and for this dataset from 1943 specifically, it is unlikely that these individuals are still alive.

On the other hand, there is a concern with the black-box nature in which the LLM processes the data given to it. After Claude completed the prompt and geocoding task, it also raised some points of awareness within the dataset to watch out for. Within these, it highlighted unexplained asterisks in the dataset. Later, we asked the LLM how to divide the work of the project in our team, without a prompt for a deep analysis or content. Claude responded and classified Hawkins, Harriet, and S. Adams as Black neighbourhoods, even though the directory does not record race. It also suggested that asterisks could be connected to race. [Chomintra (2026)](https://doi.org/10.1080/15420353.2026.2619101) explains how the black-box nature of these AI tools makes it difficult to understand their underlying biases. Ethically, this raises further questions and concerns about how LLMs are trained to address past and existing racial systems and structures. Moreover, although personal names were anonymized, retaining residential addresses and employment information may still allow individuals to be identified.


## 8. Comparing ChatGPT and Claude

Comparing both datasets and their spatial visualizations, several similarities and differences can be observed.

| Feature                     | ChatGPT | Claude |
|:----------------------------|--------:|-------:|
| Total entries               | 387     | 387    |
| Distinct addresses          | 290     | 284    |
| Recorded spouse names       | 167     | 183    |
| Recorded marital statuses   | 167     | 203    |
| Recorded occupations        | 307     | 312    |
| Recorded employers          | 221     | 256    |
| Entries with coordinates    | 257     | 380    |
| Entries without coordinates | 130     | 7      |
| Geocoding completion        | 66.4%   | 98.2%  |

<p style="text-align: center; font-size: 0.85em; color: gray;">
  Table 2: Comparison of data extraction and geocoding results for ChatGPT and Claude using the same nine pages of the Ypsilanti City Directory.
</p>

Although both models identified the same number of residents, Claude populated more attributes, particularly marital status and employer information, indicating differences in how both models interpreted the same source material.

Both models placed their points within the general region of Ypsilanti, Michigan, indicating relatively accurate geocoding at a regional level. Both showed similar spatial distributions, with most points concentrated between Ford Lake and Eastern Michigan University. This could be because Ypsilanti was a smaller town in 1943, with most residents concentrated within this area. Looking at the present-day map, the town appears to extend beyond this cluster, potentially reflecting its growth and residential expansion over time.

Both models produced a few points outside the main cluster, particularly near the airport and the neighboring city of Ann Arbor. These locations may have been included in the original directory or resulted from geocoding inaccuracies due to similar street names across neighboring cities. Moreover, some street names or addresses that existed in Ypsilanti in 1943 may no longer exist there but have similar names in neighboring cities, potentially leading to incorrect geocoding.

The main difference between the two spatial visualizations is the number of mapped points. As previously established, Claude produced significantly more geocoded entries than ChatGPT. Looking at the zoomed-out image below, we can see a greater number of orange points compared to black points. Claude's single-step approach, as opposed to ChatGPT's multi-step data processing method, resulted in a larger number of geocoded entries, with the difference being clearly visible on the map. Another noticeable difference is that Claude produced more scattered points outside the main cluster, possibly due to its higher number of geocoded entries. Several overlapping points also indicate agreement between the two geocoding approaches.

<div style="text-align: center;">
  <img src="{{ '/assets/images/Map3.png' | relative_url }}"
       alt="Comparison of ChatGPT and Claude geocoded entries in Ypsilanti, Michigan"
       style="max-width: 100%; height: auto;">
</div>

<p style="text-align: center; font-size: 0.85em; color: gray;">
  Figure 2: Zoomed-out view of the interactive map comparing ChatGPT (black) and Claude (orange), showing differences in the number and spatial distribution of geocoded entries across Ypsilanti and its surrounding areas.
</p>


## 9. Conclusion: Scale and an Ideal Source

We learned that LLMs can be efficient but not neutral in this territory of GeoAI spatial analysis. In the past, it would have taken researchers days to go over the nine pages from the directory and turn them into mappable points. However, both models still needed a human element, not only to assess their output but also to provide context through prompting. Providing geographical and historical context may have contributed to both models placing their points within the intended region of Ypsilanti. This highlights how human input can improve the interpretation of spatial data rather than relying entirely on automation. Nevertheless, Claude imported assumptions about race that were never in the source. In future work, these types of directories can be geocoded as a whole with LLMs, and with these maps, a visual historical record of activities in these cities can be recreated. It would also be interesting to use historical city directories from different years to visualize how employment patterns, residential distribution, and urban development have changed over time.

## Downloadable Datasets

The CSV datasets generated by both LLMs and used to create the interactive map are available for download below:

- [Download ChatGPT CSV Dataset]({{ '/assets/Extra/ChatGPT_Extraction.csv' | relative_url }})
- [Download Claude CSV Dataset]({{ '/assets/Extra/ypsilanti_1943_p222-230%20Claude.csv' | relative_url }})


## Prompts

The following are the original prompts used for data extraction and geocoding throughout the assignment.

### ChatGPT

#### Prompt 1 — Initial Data Extraction and Geocoding

> Ok chat, now this is extremely important. You are already familiar with Assignment 3, its context and task, and now I want you to complete this task. I will provide you with 8 pages of the Ypsilanti City Directory, from page 222 to 230. This is the city directory, and I want you to clearly read and distinguish all the important parts while understanding all the parts. I want you then to carefully, and take your time with this, I care about perfection and accuracy, not time. I need you to take each row, which is a person living in the city, and divide them into a table. The table has entries and columns that include details about each person from the text. Note, not every person has all the details, and I want you to fill this table and I want you to make sure it's correct and create a really accurate table. If a person doesn't have all entries, it's fine, just fill the entries they have. Now, in addition to that, for the locations you will need to find the longitude and latitude, and it is extremely important to make sure they are 100% correct based on the location so I can later make it into a map. Below is the table so you can know what all the categories are, and as you know, my partner in the assignment is using Claude to do this, so you need to be amazing to beat them. Once you fully understand the assignment and task at hand, tell me so I can share screenshots of the 8 pages.

The 15 table headings provided with this prompt are shown in Table 1.


#### Prompt 2 — Providing the Source Material

> The thinking is now set to high

**Attachments:** Five screenshots containing directory pages 222–230.


#### Prompt 3 — Addressing Missing Coordinates

> ok well you did not do the main part I need the long and lat because that is the whole thing that I will use to map the data. I need you to look into that I need you to figute it out and i need you to give me teh correct location this is really important


#### Prompt 4 — External Geocoding

> Ok, so what I will do is: I have an extension on Google Sheets, it's called Geocode. I will put the column of the address in one column, run the extension, and once it is run, it will give the full table. I will download it as a CSV file, feed you that file, and you combine the file with the one you already created to give me a complete CSV table ready for processing. It is important to only take the longitude and latitude from that table.


#### Prompt 5 — Combining the Datasets

> OK chat here is the new CSV file that has all the details you want. Make sure you don't flip the long and lat and combine them all to the correct csv file


### Claude

#### Prompt 1 — Data Extraction and Geocoding

> assignment 3 attached. Ok , now this is extremely important. You are already familiar with Assignment 3, its context and task, and now I want you to complete this task. I will provide you with 8 pages of the Ypsilanti City Directory, from page 222 to 230. This is the city directory, and I want you to clearly read and distinguish all the important parts while understanding all the parts. I want you then to carefully, and take your time with this, I care about perfection and accuracy, not time. I need you to take each row, which is a person living in the city, and divide them into a table. The table has entries and columns that include details about each person from the text. Note, not every person has all the details, and I want you to fill this table and I want you to make sure it's correct and create a really accurate table. If a person doesn't have all entries, it's fine, just fill the entries they have. Now, in addition to that, for the locations you will need to find the longitude and latitude, and it is extremely important to make sure they are 100% correct based on the location so I can later make it into a map. Below is the table so you can know what all the categories are, and as you know, my partner in the assignment is using chatgpt to do this, so you need to be amazing to beat them. DHS Assignment 3

> Headers:
>
> First Name
>
> Last Name
>
> Spouse Name
>
> Marital Status
>
> Occupation
>
> Employer
>
> Workplace Branch
>
> Residence Type
>
> Street No.
>
> Street Name
>
> Apt No.
>
> Full Address
>
> Source Page
>
> Latitude
>
> Longitude


---

**Ready For Grading**
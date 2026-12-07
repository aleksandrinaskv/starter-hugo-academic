---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

sections:
  - block: about.avatar
    id: about
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      # Override your bio text from `authors/admin/_index.md`?
      text:
  - block: features
    content:
      title: Skills
      items:
        - name: Experimental designs
          description: 
          icon: flask
          icon_pack: fas
        - name: Project oversight
          description: 
          icon: list-check
          icon_pack: fas
        - name: Grant writing
          description: 
          icon: pen
          icon_pack: fas
        - name: Statistics and Programming
          description:
          icon: r-project
          icon_pack: fab
        - name: fMRI data analysis
          description: 
          icon: brain
          icon_pack: fas
        - name: Qualitative analysis
          description: 
          icon: clipboard-question
          icon_pack: fas


  - block: experience
    content:
      title: Academic path
      # Date format for experience
      #   Refer to https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Assistant Professor
          company: Leiden University
          company_url: 'www.leidenuniv.nl'
          company_logo: leiden
          location: Leiden, the Netherlands
          date_start: '2024-02-01'
          date_end: ''
          description: I teach several courses to bachelor and master Psychology students (e.g., Health and Medical psychology, Clinical Neuropsychology, Innovations in Neuropsychology). As well, as I do research on placebo and nocebo effects in food metabolims and communication in serious illness.
        - title: Postdoctoral Researcher
          company: Leiden University
          company_url: 'www.leidenuniv.nl'
          company_logo: leiden
          location: Leiden, the Netherlands
          date_start: '2023-03-01'
          date_end: '2024-02-01'
          description: I worked as a scientific university partner of TNO (Netherlands Organisation for Applied Scientific Research) in the consortium  "Preparedness for pandemics". Additionally, I am involved in several research projects on placebo and nocebo effects. 
        - title: Postdoctoral Researcher
          company: McGill University, Alan Edwards Centre for Research on Pain
          company_url: 'https://www.mcgill.ca/painresearch'
          company_logo: mcgill
          location: Montreal, Canada
          date_start: '2021-03-01'
          date_end: '2023-03-01'
          description: As a part of the Rubicon fellowship from NWO, I investigated the neuroendocrine mechanisms of nocebo hyperalgesia in human and animal models.
        - title: Postdoctoral Researcher
          company: Leiden University
          company_url: 'www.leidenuniv.nl'
          company_logo: leiden
          location: Leiden, the Netherlands
          date_start: '2020-11-01'
          date_end: '2021-03-01'
          description: I taught working groups for the course "Health psychology"; lead a randomized controlled trial on the conditioning of insulin responses in diabetes type-2; and worked on the knowledge exploration for Diabetes Fonds.
        - title: PhD candidate
          company: Leiden University
          company_url: 'www.leidenuniv.nl'
          company_logo: leiden
          location: Leiden, the Netherlands
          date_start: '2015-11-01'
          date_end: '2020-11-01'
          description: Wrote a PhD thesis on classical conditioning of oxytocin responses; supervised multiple master and bachelor students.
        - title: Research Master in Behavioural Sciences
          company: Radboud University
          company_url: 'www.ru.nl'
          company_logo: radboud
          location: Nijmegen, the Netherlands
          date_start: '2013-09-01'
          date_end: '2015-06-01'
          description:
      columns: '2'
  - block: accomplishments
    content:
      # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
      title: Other roles
      subtitle:
      # Date format: https://wowchemy.com/docs/customization/#date-format
      date_format: Jan 2006
      # Accomplishments.
      #   Add/remove as many `item` blocks below as you like.
      #   `title`, `organization`, and `date_start` are the required parameters.
      #   Leave other parameters empty if not required.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - certificate_url: 
          date_end: ''
          date_start: '2022-01-01'
          description: Replications & Reversals project aims to build a crowd-driven database that describes the replications of widely known effects across social sciences.
          organization: Framework for Open and Reproducible Research Training (FORRT)
          organization_url: https://forrt.org/reversals/
          title: Project Manager
          url: 'https://forrt.org/reversals/'
        - certificate_url: 
          date_end: '2024-01-01'
          date_start: '2022-01-01'
          description: Touch Medical Intelligence is a start-up creating a digital AI health assistant. I consulted the company on the the scientifically proven behavioral health interventions. 
          organization: Touch Medical Intelligence
          organization_url: https://www.touchmedical.ca
          title: Scientific Advisor
          url: https://www.touchmedical.ca
    design:
      columns: '2'
  #- block: collection
   # id: posts
    #content:
     # title: Recent Posts
      #subtitle: ''
      #text: ''
      # Choose how many pages you would like to display (0 = all pages)
    #  count: 1
      # Filter on criteria
    #  filters:
     #   folders:
      #    - post
       # author: ""
        #category: ""
        #tag: ""
#        exclude_featured: false
#        exclude_future: false
#        exclude_past: false
#        publication_type: ""
      # Choose how many pages you would like to offset by
      offset: 0
      # Page order: descending (desc) or ascending (asc) date.
#      order: desc
#    design:
      # Choose a layout view
#      view: compact
#      columns: '2'
#  - block: portfolio
    # id: projects
   # content:
     # title: Projects
    #  filters:
   #     folders:
  #        - project
      # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
 #     default_button_index: 0
      # Filter toolbar (optional).
      # Add or remove as many filters (`filter_button` instances) as you like.
      # To show all items, set `tag` to "*".
      # To filter by a specific tag, set `tag` to an existing tag name.
      # To remove the toolbar, delete the entire `filter_button` block.
      # buttons:
      #  - name: All
      #    tag: '*'
      #  - name: Medical Communication when Breaking Bad News
      #    tag: Communication
      #  - name: Physiological Mechanisms of Placebo & Nocebo
      #    tag: Physiology
      #  - name: Replications & Reversals
      #    tag: FORRT
      #  - name: Health & Help
      #    tag: Health
#
#
#
    #design:
      # Choose how many columns the section has. Valid values: '1' or '2'.
   #   columns: '1'
  #    view: showcase
      # For Showcase view, flip alternate rows?
     # flip_alt_rows: false
#  - block: markdown
#    content:
#      title: Gallery
#      subtitle: ''
#      text: |-
#        {{< gallery album="demo" >}}
#    design:
#      columns: '1'
#  - block: collection
#    id: featured
#    content:
#      title: Featured Publications
#      filters:
#        folders:
#          - publication
#        featured_only: true
#    design:
#      columns: '2'
#      view: card
  - block: accomplishments
    content:
      title: Teaching
      date_format: Jan 2006
      items:
        - title: Bachelor's Teaching
          organization: Leiden University
          date_start: '2024-02-01'
          date_end: ''
          description: Teaching in Clinical Neuropsychology and Health and Medical Psychology.

        - title: Master's Teaching
          organization: Leiden University
          date_start: '2024-02-01'
          date_end: ''
          description: Teaching in Clinical Neuropsychology and Psychological Assessment and Interventions in Chronic Disease.

        - title: Course Coordination
          organization: Leiden University
          date_start: '2024-02-01'
          date_end: ''
          description: Coordination of the Master's course Basic Therapeutic Skills.

        - title: Professional Education
          organization: Leiden University
          date_start: '2024-02-01'
          date_end: ''
          description: Developing training programmes for healthcare professionals to optimise placebo effects and minimise nocebo effects in clinical practice.

        - title: Student Supervision
          organization: Leiden University
          date_start: '2024-02-01'
          date_end: ''
          description: Supervision of Bachelor's, Master's, and PhD students.
    design:
      columns: '2'
      - block: accomplishments
    content:
      title: Grants & Awards
      date_format: '2006'
      items:
        - title: Early Career Award
          organization: Society for Interdisciplinary Placebo Studies
          date_start: '2025-01-01'
          date_end: ''
          description: Award recognising contributions to interdisciplinary placebo research.

        - title: Research Grant (€35,000)
          organization: Leiden University Fund
          date_start: '2024-01-01'
          date_end: ''
          description: Funding for the project "Mind Over Meal: Unraveling placebo effects on hunger, food-related brain activity and food choice in normal-weight individuals and overweight individuals seeking to lose weight".

        - title: Travel Grant (CAD 1,000)
          organization: Quebec Pain Research Network
          date_start: '2022-01-01'
          date_end: ''
          description: Travel support to attend the Neuroscience 2022 conference in San Diego, USA.

        - title: Travel Grant (USD 800)
          organization: International Association for the Study of Pain
          date_start: '2022-01-01'
          date_end: ''
          description: Travel support to attend the 2022 World Congress on Pain in Toronto, Canada.

        - title: Rubicon Fellowship (€120,000)
          organization: Dutch Research Council (NWO)
          date_start: '2020-01-01'
          date_end: ''
          description: Individual research fellowship supporting two years of research at McGill University, Canada. Project: "How stress affects our pain memory: the effects of cortisol on conditioned hyperalgesia".

        - title: Best Article of the Year Award
          organization: Health, Medical and Neuropsychology Unit, Leiden University
          date_start: '2019-01-01'
          date_end: ''
          description: Award for the article "Placebo effects in the neuroendocrine system: learned oxytocin responses".

        - title: Research Grant
          organization: Dutch Diabetes Research Foundation
          date_start: '2019-01-01'
          date_end: ''
          description: Project "Knowledge Exploration: Gender-, sex differences and diabetes". PI: A.M.W. Evers. Contributed to the grant application and proposal development and subsequently conducted the proposed research as a postdoctoral researcher.

        - title: Research Grant
          organization: ZonMw and Dutch Diabetes Research Foundation
          date_start: '2018-01-01'
          date_end: ''
          description: Project "Conditioning of insulin responses: A high-risk, high-gain intervention for type 2 diabetes". PIs: A.M.W. Evers and H. Pijl. Contributed to the grant application and proposal development; subsequently coordinated and led the clinical trial as a postdoctoral researcher.

        - title: Best Poster Award
          organization: European Society for Cognitive and Affective Neuroscience
          date_start: '2018-01-01'
          date_end: ''
          description: Award at the 4th International Conference of the European Society for Cognitive and Affective Neuroscience.

        - title: APS Young Scholar Scholarship Award (USD 400)
          organization: American Psychosomatic Society
          date_start: '2017-01-01'
          date_end: ''
          description: Scholarship supporting attendance at the 76th Annual Scientific Meeting in Louisville, Kentucky, USA.

        - title: Research Scholarship (€3,000)
          organization: Honors Academy, Radboud University
          date_start: '2014-01-01'
          date_end: ''
          description: Scholarship supporting an international research project at the Center for Anxiety and Related Disorders, Boston University, USA.
    design:
      columns: '2'

    design:
      columns: '1'
  - block: markdown
    id: publications
    content:
      title: Publications
      text: |
        
        ## 2026

        - **Cholecystokinin input from the anterior cingulate cortex to the lateral periaqueductal gray mediates nocebo pain behavior in mice.** Poulson, S. J., Skvortsova, A., Zahra, F. T., Boorman, D. C., Karimi, S. A., Paz, L. V., Cui, W., Mandatori, A., Burek, J., Siddiqi, Z., et al. *Nature Communications*.

        - **Methodological considerations for designing and conducting open-label placebo trials.** Hartmann, H., Müßgens, D., Asan, L., Skvortsova, A., Kleine-Borgmann, J., Schmidt, K., Fernandez, A., Phalip, J., Wessels, J., Valerio, M., et al. *Pain*, 167(10), 2248.

        - **Evaluating virtual reality communication training in nursing and medical education: A multi-country cross-sectional study.** Saab, M. M., O'Donovan, M., Koç, İ., Kenny, J., Hrdlička, J., Wild, J., Zielina, M., Hrdličková, L., Rusinová, K., Loučka, M., et al. *Nurse Education Today*, 106985.

        - **Expectation shapes hunger and craving: Placebo effects of verbal suggestion on food-related experiences.** Al-Awan, Z., Prinea, E., & Skvortsova, A. *Annals of Behavioral Medicine*, 60(1), kaag036.

        - **Virtual Reality Communication Training in Health Professions Education: A Multi-Country Evaluation.** Saab, M. M., O'Donovan, M., Koç, İ., Kenny, J., Hrdlička, J., Wild, J., Zielina, M., Hrdličková, L., Rusinová, K., Loučka, M., et al. Publication details not yet available.

        - **Virtual reality in communication training: Comparison of two scenarios for delivering bad news from the perspective of medical students and educators in Germany.** Klemmt, M., Krauss, S. H., Bausewein, C., Rosenbusch, J., Saab, M. M., Hartigan, I., Skvortsova, A., Van Vliet, L. M., Alves, P. J. P., Hrdlicka, J., et al. *GMS Journal for Medical Education*, 43(7), Doc98.

        - **Tracking and mainstreaming replications in the social, cognitive, and behavioral sciences.** Hartmann, H., Azevedo, F., Röseler, L., Wallrich, L., Aldoh, A., Elsherif, M., Liu, M., O’Mahoney, R., Pavlović, Z., Reason, R. OSF, 2026.

        ## 2025

        - **Acceptability of virtual reality for training health professions students in serious illness communication: A cross-sectional study with educators.** Skvortsova, A., Stiel, S., Afshar, K., Röwer, H. A. A., Bausewein, C., Hartigan, I., Saab, M. M., Pereira, S. M., Hernández-Marrero, P., Hrdlička, J., et al. *PEC Innovation*, 7, 100411.

        - **Innovations in communication training for medical and nursing students: Virtual reality communication tool for application and evaluation with key stakeholders and students (VR-TALKS)—a study protocol.** Röwer, H. A. A., Skvortsova, A., Saab, M. M., Hartigan, I., Bausewein, C., Pereira, S. M., Hernández-Marrero, P., Hrdlička, J., Rusinová, K., Loučka, M., et al. *PEC Innovation*, 100426.

        - **Bestiary of questionable research practices in psychology.** Nagy, T., Hergert, J., Elsherif, M. M., Wallrich, L., Schmidt, K., Waltzer, T., Payne, J. W., Gjoneska, B., Seetahul, Y., Wang, Y. A., et al. *Advances in Methods and Practices in Psychological Science*, 8(3), 25152459251348431.

        ## 2024

        - **The role of self-reported and physiological stress in nocebo hyperalgesia.** Skvortsova, A., Meeuwis, S. H., Derksen, S., Kerkkänen, K., Sutter, E., Evers, A. W. M., & Veldhuijzen, D. S. *Biological Psychology*, 190, 108818.

        - **The replication database: Documenting the replicability of psychological science.** Röseler, L., Kaiser, L., Doetsch, C., Klett, N., Seida, C., Schütz, A., Aczel, B., Adelina, N., Agostini, V., Alarie, S., et al. *Journal of Open Psychology Data*, 12(1), 8.

        ## 2023

        - **Implicit gender bias in the diagnosis and treatment of type 2 diabetes: A randomized online study.** Skvortsova, A., Meeuwis, S. H., Vos, R. C., Vos, H. M. M., van Middendorp, H., Veldhuijzen, D. S., & Evers, A. W. M. *Diabetic Medicine*, 40(8), e15087.

        - **Influencing the insulin system by placebo effects in patients with diabetes type 2 and healthy controls: A randomized controlled trial.** Skvortsova, A., Veldhuijzen, D. S., van Dillen, L. F., Zech, H., Derksen, S. M. J. C., Sars, R. H., Meijer, O. C., Pijl, H., & Evers, A. W. M. *Psychosomatic Medicine*, 85(6), 551.

        - **Can Expectations Affect Contagious Itch?: An Online Study on the Effects of Positive and Negative Suggestions on Auditory-induced Itch.** Meeuwis, S. H., Skvortsova, A., van Laarhoven, A. I. M., Holle, H., & Evers, A. W. M. *Acta Dermato-Venereologica*, 103.

        ## 2022

        - **Increasing the effectiveness of a physical activity smartphone intervention with positive suggestions: Randomized controlled trial.** Skvortsova, A., Rodrigues, T. C., de Buisonjé, D., Kowatsch, T., Santhanam, P., Veldhuijzen, D. S., van Middendorp, H., & Evers, A. *Journal of Medical Internet Research*, 24(3), e32130.

        - **Olfactory exposure to late-pregnant and lactating mice causes stress-induced analgesia in male mice.** Rosen, S. F., Lima, L. V., Chen, C., Nejade, R., Zhao, M., Nemoto, W., Toprak, E., Skvortsova, A., Tansley, S. N., Zumbusch, A., et al. *Science Advances*, 8(20), eabi9366.

        - **Can contagious itch be affected by positive and negative suggestions?** Meeuwis, S. H., Skvortsova, A., van Laarhoven, A. I. M., Holle, H., & Evers, A. W. M. *Experimental Dermatology*, 31(12), 1853–1862.

        - **Tracking and mainstreaming replications in the social, cognitive, and behavioral sciences.** Hartmann, H., Azevedo, F., Röseler, L., Wallrich, L., Aldoh, A., Elsherif, M., Liu, M., O’Mahoney, R., Pavlović, Z., & Reason, R. OSF, 2026.

        ## 2021

        - **Food anticipatory hormonal responses: A systematic review of animal and human studies.** Skvortsova, A., Veldhuijzen, D. S., Kloosterman, I. E. M., Pacheco-López, G., & Evers, A. W. M. *Neuroscience & Biobehavioral Reviews*, 126, 447–464.

        ## 2020

        - **Effects of oxytocin on placebo and nocebo effects in a pain conditioning paradigm: A randomized controlled trial.** Skvortsova, A., Veldhuijzen, D. S., van Middendorp, H., Colloca, L., & Evers, A. W. M. *The Journal of Pain*, 21(3–4), 430–439.

        - **Effects of oxytocin administration and conditioned oxytocin on brain activity: An fMRI study.** Skvortsova, A., Veldhuijzen, D. S., de Rover, M., Pacheco-López, G., Bakermans-Kranenburg, M., van IJzendoorn, M., Chavannes, N. H., van Middendorp, H., & Evers, A. W. M. *PLOS ONE*, 15(3), e0229692.

        ## 2019

        - **Conditioned hormonal responses: A systematic review in animals and humans.** Skvortsova, A., Veldhuijzen, D. S., Kloosterman, I. E. M., Meijer, O. C., van Middendorp, H., Pacheco-López, G., & Evers, A. W. M. *Frontiers in Neuroendocrinology*, 52, 206–218.

        - **Placebo effects in the neuroendocrine system: Conditioning of the oxytocin responses.** Skvortsova, A., Veldhuijzen, D. S., Pacheco-López, G., Bakermans-Kranenburg, M., van IJzendoorn, M., Smeets, M. A. M., Wilderjans, T. F., Dahan, A., Van den Bergh, O., Chavannes, N. H., et al. *Psychosomatic Medicine*, 82(1), 47.

        - **Biobehavioral and Neurobiological mechanisms of placebo effects.** Evers, A., Skvortsova, A., Meeuwis, S. H., Necka, E. A., Piedimonte, A., & Peters, M. *Psychosomatic Medicine*, 81(4), A204–A205.

        ## 2018

        - **Enhancing placebo effects in somatic symptoms through oxytocin.** Skvortsova, A., Veldhuijzen, D. S., van Middendorp, H., Van den Bergh, O., & Evers, A. W. M. *Psychosomatic Medicine*, 80(4), 353.

        ## 2016

        - **Deliberative versus intuitive psychodiagnostic decision.** Skvortsova, A., Schulte-Mecklenbeck, M., Jellema, S., Sanfey, A., Witteman, C., et al. *Psychology*, 7(12), 1438.

        ## 2014

        - **Examining adolescents’ well-being: How do the orientations to happiness relate to their leisure time activities?** Wagner, L., Conrad, D., Gajić, N., Kácha, O., Martinović, K., Skvortsova, A., van Doeselaar, L., & Voitenko, D. *Journal of European Psychology Students*, 5(2).

    design:
      columns: '1'
#  - block: collection
#    id: talks
#    content:
#      title: Recent & Upcoming Talks
#      filters:
#        folders:
#          - event
#    design:
#      columns: '2'
#      view: compact
#  - block: tag_cloud
#    content:
#      title: Popular Topics
#    design:
#      columns: '2'
#  - block: contact
#    id: contact
#    content:
#      title: Contact
#      subtitle:
#      text: |-
#        Are you a student searching for a research internship or thesis placement? Or a researcher interested in one of the topics I am working on? I am always happy to collaborate! 
#       Contact (add or remove contact options as necessary)
#      email: a.skvortsova@fsw.leidenuniv.nl
#      phone: 888 888 88 88
#      appointment_url: 'https://calendly.com'
#      address:
#        street: Wassenaarseweg 52
#        city: Leiden
#        region: CA
#        postcode: '2333 AK'
#        country: the Netherlands
#        country_code: NL
#      directions: Enter Building 1 and take the stairs to Office 200 on Floor 2
#      office_hours:
#        - 'Monday 10:00 to 13:00'
#        - 'Wednesday 09:00 to 10:00'
#      contact_links:
#        - icon: twitter
#          icon_pack: fab
#          name: DM Me
#          link: 'https://twitter.com/Twitter'
#        - icon: skype
#          icon_pack: fab
#          name: Skype Me
#          link: 'skype:echo123?call'
#        - icon: video
#          icon_pack: fas
#          name: Zoom Me
#          link: 'https://zoom.com'
#       Automatically link email and phone or display as text?
#      autolink: true
#       Email form provider
#      form:
#        provider: netlify
#        formspree:
#          id:
#        netlify:
#           Enable CAPTCHA challenge to reduce spam?
#          captcha: false#
#    design:
#      columns: '2'
---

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

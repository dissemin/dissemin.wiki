Below is list of our meetings hold and what we discussed.

# 2019-04-30

## Topics

- [x] Feedback of OpenIng regarding hosting of Dissemin
  - OpenING is going to use our own instance.
  - OpenING can support through servers / billing, but cannot do any donations.
  - Possibility to host it completely at Damstadt.
  - @beckstefan More investigation on eduGain, c.f. https://services.renater.fr/federation/index  https://services.renater.fr/federation/docs/fiches/sp_edugain_enabled 
- [x] Issue [#577](https://github.com/dissemin/dissemin/issues/577) - More information on / advertisement of Dissemin and Open Access
  - Items to add: list of supported open repositories, more details on green OA, how many papers have been deposited, success stories.
  - Let's write the content and see the design from there!
  - Deadline for content: 2019-05-11
- [x] PR [#701](https://github.com/dissemin/dissemin/pull/701) - What to do with OA Button
  - Invert "Data provided by SHERPA / ROMEO" line and "Contact authors" line to make two blocks.
- [x] For OpenIng we like to create additional metadata to make the moderation process on the institutional repositories easier.
  - Creating XSD, the target namespace should be https://dissem.in/terms/ or similar 
  - XSD should be part of the documentation
  - Scheme to be presented in the documentation for repository administrators
  - Principle: METS allows to add extra metadata in a bundle. That extra metadata is normally ignored by the target repository but it is still stored and it would be useful to use that mechanism to add some Dissemin internal metadata there, that can be used later on for maintenance. A schema for that can be added in our docs, and we can use something like "https://dissem.in/terms/" as a namespace.
- [x] Programming for deposition in institutional repositories. 
  - Directly merge changes into master branch
  - Layer-Structure, reuse existing structure
  - requests with mocking
  - Integration into documentation for developers and repo administrators
  - revamping the tests for the deposit protocols will require mocking HTTP requests and that could be a bit tricky for HAL since it does not use the "requests" library but "httplib", but we can refactor the depositing code to mock methods instead.

## Minutes


##OpenING position with respect to Dissemin


   * OpenING is going to use our own instance.
   * OpenING can support through servers / billing, but cannot do any donations.
   * Possibility to host it completely at Damstadt.

##EduGain / Shibboleth


   * Free? Registration?
   * We should probably investigate it more.
   * \url{https://services.renater.fr/federation/index} for the French side. \url{https://services.renater.fr/federation/docs/fiches/sp\_edugain\_enabled} of interest as well.

##Front page


   * Items to add: list of supported open repositories, more details on green OA, how many papers have been deposited, success stories.
   * Let's write the content and see the design from there!

##OA Button


   * Invert "Data provided by SHERPA / ROMEO" line and "Contact authors" line to make two blocks.

##XSD / Deposition in instutional repositories


   * Scheme to be presented in the documentation
   * Principle: METS allows to add extra metadata in a bundle. That extra metadata is normally ignored by the target repository but it is still stored and it would be useful to use that mechanism to add some Dissemin internal metadata there, that can be used later on for maintenance. A schema for that can be added in our docs, and we can use something like "\url{https://dissem.in/terms/}" as a namespace.

##Other repositories connector


   * SWORD connector: can be developed in master, it does not need to be fully functional when we push it there
   * revamping the tests for the deposit protocols will require mocking HTTP requests and that could be a bit tricky for HAL since it does not use the "requests" library but "httplib", but we can refactor the depositing code to mock methods instead.
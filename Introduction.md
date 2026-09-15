The [DESTINY repository](https://github.com/destiny-evidence/destiny-repository) contains references collected from [OpenAlex](https://openalex.org/) and therefore primarily represents a database of scientific literature. The references can be enriched with additional information through so-called enhancements. Enhancements can contain different types of information, such as labels, countries, or other annotations, and can originate from different sources, including human annotations, machine-learning classifiers, or Named Entity Recognition (NER).

The DESTINY repository supports the automated creation of these enhancements through robots. A robot is a process that retrieves references from the repository, applies a specific enhancement method, and submits the resulting enhancements back to the repository. This allows large numbers of references to be enriched automatically and reproducibly.

This wiki collects information gathered in collaboration with the team behind the DESTINY repository while implementing the two base classes in this repository and deploying three robots based on these classes. It documents the relevant concepts, implementation details, and workflows needed to develop, operate, and deploy DESTINY robots.



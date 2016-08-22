The BundleCorpusReader tool generates lexical bundles (in this understanding, n-grams that do not cross punctuation, aside from word-internal punctuation) from a corpus, and a text file that describes the contents of that corpus.

The tool makes certain assumptions about the layout of the corpus, based on what was considered interesting for the purposes of extraction from the National Corpus of Irish. The top level directory corresponds to the type of document (fiction, non-fiction, etc.), with the second level divided by the nativeness of the author (as Irish is a minority language, and the majority of its speakers are second-language speakers, it's important to be able to distinguish between native and non-native writings), containing the files from the corpus.

The corpus description file is a tab-delimited text file which contains three fields: the file name, the author, and the year of publication. The year of publication is needed to produce output data similar to that used in the Google n-gram viewer, while the author field is used as a threshold to ensure the output is representative of the language, rather than the idiolect of an individual writer.

The tool was written because of a number of perceived limitations in available tools, such as kfNgram: for example, existing tools have poor support for Unicode. kfNgram in particular has a default mode of operation that replaces punctuation with spaces, leading to large numbers of n-grams that ought to have contained punctuation. This can be somewhat mitigated by treating punctuation as 'tokens', but this would lead to words containing hyphens or apostrophes being treated as 3 tokens, rather than one.

The tool is invoked using `BundleCorpusReader [corpus] [corpus description file]`

The output is another tab delimited text file containing the n-gram, its frequency, the number of unique authors to use it, the number of areas (fiction, etc.) it appears in, a comma separated list of the authors who used it, and a comma separated list of areas it appears in.

+ [WordNet](#wordnet)
+ [SynSet](#synset)
+ [Synonym](#synonym)

## WordNet

To load the WordNet KeNet,

	a = WordNet()

To load a particular WordNet,

	domain = WordNet("domain_wordnet.xml");

To bring all the synsets,

	synSetList(self) -> list

To bring a particular synset,

	getSynSetWithId(self, synSetId: str) -> SynSet

And, to bring all the meanings (Synsets) of a particular word, the following is used.

	getSynSetsWithLiteral(self, literal: str) -> list

## SynSet

Synonym is procured in order to find the synonymous literals of a synset.

	getSynonym(self) -> Synonym
	
In order to obtain the Relations inside a synset as index based, the following method is used.

	getRelation(self, index: int) -> Relation

For instance, all the relations in a synset,


	for i in range(synset.relationSize()):
		relation = synset.getRelation(i);
		...

## Synonym

The literals inside the Synonym are found as index based with the following method.

	getLiteral(self, index: int) -> Literal

For example, all the literals inside a synonym can be found with the following:

	for i in range(synonym.literalSize()):
		literal = synonym.getLiteral(i);
		...

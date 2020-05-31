+ [WordNet](#wordnet)
+ [SynSet](#synset)
+ [Synonym](#synonym)

## WordNet

Türkçe WordNet KeNet'i yüklemek için

	a = WordNet()

Belirli bir WordNet'i yüklemek için

	domain = WordNet("domain_wordnet.xml");

Tüm synsetleri getirmek için

	synSetList(self) -> list

Belirli bir synseti getirmek için

	getSynSetWithId(self, synSetId: str) -> SynSet

Belirli bir kelimenin tüm anlamlarını (Synsetlerini) getirmek için

	getSynSetsWithLiteral(self, literal: str) -> list

## SynSet

Bir synsetin eş anlamlı literallerini bulmak için Synonym elde edilir.

	getSynonym(self) -> Synonym
	
Bir synsetin içindeki Relation'ları indeks bazlı elde etmek için

	getRelation(self, index: int) -> Relation

metodu ile bulunur. Örneğin, bir synsetin içindeki tüm ilişkiler

	for i in range(synset.relationSize()):
		relation = synset.getRelation(i);
		...

## Synonym

Synonym'in içindeki literaller indeks bazlı

	getLiteral(self, index: int) -> Literal

metodu ile bulunur. Örneğin, bir synonym içindeki tüm literaller

	for i in range(synonym.literalSize()):
		literal = synonym.getLiteral(i);
		...

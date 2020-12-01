# Starting a WLV collection file

The root element of an XML-WLV file for collection is called wlv (see also for wine-labels). For a collection, it contains two main sections: the [[metadata]] and the [[labels]]. The wlv element here has two attributes: the [[collectionID]] and an [[URL]].

---

# The collection metadata
In the metadata, we want to give further information about the collection at hand. 
We collect the data about the collection title in the element [[title]] (which itself is attributed with text). Another element forms the [[editor]] who is the person that created the file for the collection. Further elements are the [[owner]], [[institution]], [[address]] and a [[date]].
To specify the collection, one can also add an [[address]] and a [[date]] for where the collection comes from and when it was collected.
It is also important to mark the [[license]]. Other elements are the [[curator]] (s) who are responsible for describing the collection as a file. 
Finally, the [[description]] element provides the possibility to add a textual description of the wine label collection.

---

# The labels

To the collection, we also want to add the labels that are included. 
Therefore, we add the [[labels]] element, which itself contains different [[label]] elements. A label should be attributed with its [[labelID]] so that we can identify it.

---
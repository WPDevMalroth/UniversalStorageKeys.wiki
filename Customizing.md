Look in the "Items" subdirectory of this package for example items. In each file, there is a block near the top that looks like this:

`        public override List<StoreEntry> EntryStructure
        {
            get
            {
                List<StoreEntry> entry = base.EntryStructure;
            
                entry.Add( ... ) );
                ...

                return entry;
            }
        }`

You can modify this to suit your needs, or make new items based on these examples.
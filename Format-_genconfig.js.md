Basic membuat file _genconfig:
```javascript
'use strict'

const dbtype = global.dbtype;
const comp = global.comp;

module.exports = {
	title: "Title Page",

	persistent: {

	},

	schema: {
		header: 'Title Page',
		detils: {
		}
	}


}
```

Bila ingin membuat single form:
```javascript
'use strict'

const dbtype = global.dbtype;
const comp = global.comp;

module.exports = {
	title: "Title Page",

	persistent: {
		nama_table: {
			comment: 'Comment untuk table yang akan di generate juga ke SQL',
			primarykeys: ['id'],

			// field-field yang akan di generate pada table
			data: {
				id: { },
				nama: { },
				alamat: { },	
			},

			// field yang sifatnya unique pada table
			uniques: {
				'nama': ['nama']
			},

			// define pencarian pada field yang di ingin kan
			defaultsearch: ['id', 'nama'],
		}
	},

	schema: {
		header: 'Title Page',
		detils: {

		}
	}

}
```
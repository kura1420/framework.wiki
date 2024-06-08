Format Template:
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

Berikut sample bila ingin membuat single data:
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

Bila ingin membuat Master Detail
```javascript
'use strict'

const dbtype = global.dbtype;
const comp = global.comp;

module.exports = {
	title: "Title Page",

	persistent: {
		table_header: {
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
		},

		table_detail: {
			primarykeys: ['id'],

			// field-field yang akan di generate pada table
			data: {
				id: { },
				nama: { },
				alamat: { },
				header_id: { },
			},

			// field yang sifatnya unique pada table
			uniques: {
				
			},

			// define pencarian pada field yang di ingin kan
			defaultsearch: [ ],
		}
	},

	schema: {
		header: 'Title Page',
		detils: {
			table_detail: {
				title: 'Detail Page', table: 'table_detail', form: true, headerview: 'header_id',
				editorHandler: true,
				listHandler: true
			},
		}
	}

}
```

Bila ingin membuat Master-Detail dengan jumlah banyak
```javascript
'use strict'

const dbtype = global.dbtype;
const comp = global.comp;

module.exports = {
	title: "Title Page",

	persistent: {
		table_header: {
			// sample seperti sebelumnya
		},

		table_detail_satu: {
			primarykeys: ['id'],

			// field-field yang akan di generate pada table
			data: {
				id: { },
				nama: { },
				alamat: { },
				header_id: { },
			},

			// field yang sifatnya unique pada table
			uniques: {
				
			},

			// define pencarian pada field yang di ingin kan
			defaultsearch: [ ],
		},

		table_detail_dua: {
			primarykeys: ['id'],

			// field-field yang akan di generate pada table
			data: {
				id: { },
				nama: { },
				alamat: { },
				header_id: { },
			},

			// field yang sifatnya unique pada table
			uniques: {
				
			},

			// define pencarian pada field yang di ingin kan
			defaultsearch: [ ],
		}
	},

	schema: {
		header: 'Title Page',
		detils: {
			table_detail_satu: {
				title: 'Detail Page', table: 'table_detail', form: true, headerview: 'header_id',
				editorHandler: true,
				listHandler: true
			},

			table_detail_dua: {
				title: 'Detail Page', table: 'table_detail', form: true, headerview: 'header_id',
				editorHandler: true,
				listHandler: true
			},
		}
	}

}
```
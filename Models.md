### Projeto

- **Tipo**: `ChoiceField`
- **Status**: `ChoiceField`
- **Versão**: `CharField`
- **Atualizado**: `DateTimeField`
- **Publicado**: `BooleanField`
- **Coordenadores**: `ManyToManyField`
- **Tecnologias**: `ManyToManyField`
- **Imagens**: `ImageField`
- **Membros**: `ManyToManyField`
- **Notícias**: `ManyToManyField`
- **Publicações**: `ManyToManyField`
- **Parceiros**: `ManyToManyField`
- **Campo Adicional**: `JSONField`


### Links

<!-- esse link está relacionado com projetos ou membros? -->

- **Icone**: `CharField`
- **URL**: `URLField`

### Membros

- **Tipo**: `ChoiceField`
- **Nome**: `CharField`
- **Email**: `EmailField`
- **Links**: `ManyToManField`

### Publicações

- **Tipo**: `ChoiceField`
- **Ano**: `IntegerField`
- **Título**: `CharField`
- **Data**: `DateTimeField`
- **Resumo**: `TextField`
- **Referências**: `ManyToManyField`
- **Local**: `CharField`
- **Arquivo**: `FileField`
- **Link**: `URLField`
- **Local**: `CharField` <!-- para Conferências -->
- **Autores**: `ManyToManyField`

### Notícias

> Nota: Esses dados virão de outro banco de dados, o Fábrica News


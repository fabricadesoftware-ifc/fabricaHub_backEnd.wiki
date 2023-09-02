### Projeto

- **Tipo**: `ChoiceField`
- **Status**: `ChoiceField`
- **Versão**: `CharField`
- **Atualizado**: `DateTimeField`
- **Publicado**: `BooleanField`
- **Coordenadores**: `ManyToManyField`
- **Tecnologia**: `ManyToManyField`
- **Imagens**: `ImageField`
- **Membros**: `ManyToManyField`

### Links

- **Type**: `CharField`
- **Link**: `URLField`
- **Adicionais**: `TextField`

### Novidades

- **Tags**: `ManyToManyField`
- **Title**: `CharField`
- **Icon**: `ImageField`

### Membros

- **Tipo**: `ChoiceField`
- **Nome**: `CharField`
- **Email**: `EmailField`
- **Links**: `ForeignKey`
- **Type**: `CharField`
- **Link**: `URLField`

### Publicações

> Nota: Esses dados virão de outro banco de dados, o Fábrica News

- **Ano**: `IntegerField`
- **Title**: `CharField`
- **Data**: `DateTimeField`
- **Descrição**: `TextField`
- **Local**: `CharField`
- **Link**: `URLField`
- **Membro**: `ManyToManyField`

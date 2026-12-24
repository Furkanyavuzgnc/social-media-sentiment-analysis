# Data

The survey data is not included in this repository, for privacy reasons. The code expects a file named `survey_responses.xlsx` in this folder, with one participant per row and at least these columns (the names must match exactly):

- Paylaşımlarınızın beğeni ve yorum alması sizin için ne kadar önemli?
- Sosyal medyada geçirdiğiniz süreyi kısıtlamak ister misiniz?
- Sosyal medyada maruz kaldığınız olumsuz içerikler gününüzü etkiliyor mu?
- Sosyal medyada gördüğünüz olumlu içerikler sizi mutlu ediyor mu?
- Sosyal medyada insanlar hakkında hızlı yargıya varıyor musunuz?
- Sosyal medyada geçirdiğiniz zamanı nasıl değerlendiriyorsunuz?
- Sosyal medya hayatınızı nasıl etkiliyor?
- Sosyal medya kullanmadığınız günlerde kendinizi nasıl hissediyorsunuz?
- Sosyal medya bağımlısı olduğunuzu düşünüyor musunuz?

By default, `single_response_analysis.ipynb` selects index 41. If your file has fewer rows, change the `row_index` value.

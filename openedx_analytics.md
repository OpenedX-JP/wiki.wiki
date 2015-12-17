<img src="https://open.edx.org/sites/default/files/wysiwyg/enrollment_verified.png" />

# Open edXとラーニング・アナリティクス

edXプラットフォームは「ビッグデータ」時代に設計されたLMS (Learning Management System）であり，
MOOCサービスから得られたデータを用いて教授法および学習に関する研究（research on pedagogy or learning about learning）をおこない，
その結果にもとづいて教育サービスとシステムを改善するという方針で設計されている。
これらの思想は，[edX – Research & Pedagogy](https://www.edx.org/about/research-pedagogy)や，[edX Research Guide](https://edx.readthedocs.org/en/latest/)に見ることができる。
どのような研究がおこなわれているかは，[HarvardX – Research](http://harvardx.harvard.edu/research)が参考になる。

edXの[アーキテクチャの設計](https://open.edx.org/contributing-to-edx/architecture)には，Analytics機能があらかじめそなえられている。
さらにこの機能は[Analytics Pipeline](https://open.edx.org/sites/default/files/wysiwyg/open-edx-pages/edX_Architecture_Analytics.png)によって拡張することも可能である。

## Open edXで得られるデータ

Open edXでは，従来の教育研究で用いられた受講者のプロフィール，コンテンツ，テスト，ディスカッションフォーラムのデータなどに加えて，受講者の行動履歴を利用することができる。
行動履歴データは，Amazon S3上にJSON形式で蓄積される。
これらの分析結果は自動的に分析されてMySQLに保存される。インストラクターや管理者はDjangoアプリケーションから分析結果を見ることができる。

Open edXの各データのフォーマットやスキームは以下のように公開されている。

- Event & Tracking logs
    https://edx.readthedocs.org/en/latest/internal_data_formats/tracking_logs.html#tracking-logs
- Student Info and Progress Data
    https://edx.readthedocs.org/en/latest/internal_data_formats/sql_schema.html
- Course Content Data
    https://edx.readthedocs.org/en/latest/internal_data_formats/course_structure.html
- Discussion Forums Data
    https://edx.readthedocs.org/en/latest/internal_data_formats/discussion_data.html
- Wiki Data
    https://edx.readthedocs.org/en/latest/internal_data_formats/wiki_data.html
- Institution-wide Data
    https://edx.readthedocs.org/en/latest/internal_data_formats/institution_data.html
    
## Open edXのAnalytics機能

Open edXのAnalytics機能では，コースや受講者が以下のように視覚化される。

### [edX Insights] Student performance on graded problems
[https://open.edx.org/features/student-performance-graded-problems-edx-insights-0](https://open.edx.org/features/student-performance-graded-problems-edx-insights-0)
![](https://open.edx.org/sites/default/files/wysiwyg/problems%20in%20an%20assignment.png)
![Insights_performance](https://open.edx.org/sites/default/files/wysiwyg/Insights_performance.png)

### [edX Insights] Enrollment history broken down by honor code and verified certificates
[https://open.edx.org/features/enrollment-history-broken-down-honor-code-and-verified-certificates-edx-insights](https://open.edx.org/features/enrollment-history-broken-down-honor-code-and-verified-certificates-edx-insights)
![](https://open.edx.org/sites/default/files/wysiwyg/enrollment_verified.png)

### [edX Insights] Course analytics
[https://open.edx.org/features/edx-insights-our-course-analytics-product-now-available](https://open.edx.org/features/edx-insights-our-course-analytics-product-now-available)

![](https://open.edx.org/sites/default/files/wysiwyg/enrollment_verified.png)

![](https://open.edx.org/sites/default/files/wysiwyg/Geography.png)

### [edX Insights] Student demographic data
[https://open.edx.org/features/student-demographic-data-added-edx-insights](https://open.edx.org/features/student-demographic-data-added-edx-insights)
![](https://open.edx.org/sites/default/files/wysiwyg/age_chart_MOOC.png)

### [edX Insights] IN PROGRESS
- Per-video activity report
- Identifying at-risk and disengaged students

## その他のOpen edXデータの分析，視覚化例

- [VisMOOC](http://vis.cse.ust.hk/vislab_homepage/projects/vismooc_pacificvis/)

    The Hong Kong University of Science and TechnologyによるedXデータの視覚化。
    

    
    

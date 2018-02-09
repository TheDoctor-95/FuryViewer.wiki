Step by step guide for adding JPA Criteria queries to your JHipster project:

Create the new entity with JPA Criteria queries in order to add filtering capabilities automatically.

—> Open new terminal from IntelliJ 
—> Create new entity: 
yo jhipster:entity [entity_name]


? Do you want to use separate service class for your business logic? Yes, select services or service implementation.
? Do you want to add filtering? Dynamic filtering for the entities with JPA Static metamodel (yes because the whole purpose of this is to create the JPA Criteria queries).

JHipster generated pom.xml includes this:

 ```xml
<!-- For JPA static metamodel generation -->
                        <path>
                            <groupId>org.hibernate</groupId>
                            <artifactId>hibernate-jpamodelgen</artifactId>
                            <version>${hibernate.version}</version>
                        </path>
 ```

You can see the configuration in our project:

https://github.com/TheDoctor-95/FuryViewer/blob/master/pom.xml#L406-L424

For the first you will have to follow the next step in order to generate the metamodel:

—> Intellij IDEA: On the right panel select “Maven Projects” —> “spring-boot” —> “spring-boot.run” double click will execute it.

That will solve any compilation problems and then you can re run the project.

This is how the new generated code implements JPA Criteria queries using Spring Data JpaSpecificationExecutor:

MovieRepository.java is extending JpaSpecificationExecutor in order to use Spring Data JPA Criteria queries integration. 

```Java
public interface MovieRepository extends JpaRepository<Movie, Long> , JpaSpecificationExecutor<Movie>{
```
MovieQueryService.java

```Java
@Service
@Transactional(readOnly = true)
public class MovieQueryService extends QueryService<Movie> {

    ...
    /**
     * Return a {@link Page} of {%link MovieB} which matches the criteria from the database
     * @param criteria The object which holds all the filters, which the entities should match.
     * @param page The page, which should be returned.
     * @return the matching entities.
     */
    @Transactional(readOnly = true)
    public Page<Movie> findByCriteria(MovieBCriteria criteria, Pageable page) {
        log.debug("find by criteria : {}, page: {}", criteria, page);
        final Specifications<Movie> specification = createSpecification(criteria);
        return movieRepository.findAll(specification, page);
    }
```

```Java
/**
 * Criteria class for the MovieB entity. This class is used in MovieBResource to
 * receive all the possible filtering options from the Http GET request parameters.
 * For example the following could be a valid requests:
 * <code> /movie-bs?id.greaterThan=5&amp;attr1.contains=something&amp;attr2.specified=false</code>
 * As Spring is unable to properly convert the types, unless specific {@link Filter} class are used, we need to use
 * fix type specific filters.
 */
public class MovieBCriteria implements Serializable {
    private static final long serialVersionUID = 1L;


    private LongFilter id;

    private StringFilter name;

    private LocalDateFilter release_date;

    private StringFilter description;

    private DoubleFilter duration;

    private StringFilter imdb_id_external_api;

    private StringFilter img_url;

    private StringFilter awards;

    private LocalDateFilter dvd_release;

    private LongFilter countryId;

    private LongFilter companyId;

    public MovieBCriteria() {
    }

    public LongFilter getId() {
        return id;
    }

    public void setId(LongFilter id) {
        this.id = id;
    }

    public StringFilter getName() {
        return name;
    }

    public void setName(StringFilter name) {
        this.name = name;
    }

    public LocalDateFilter getRelease_date() {
        return release_date;
    }

    public void setRelease_date(LocalDateFilter release_date) {
        this.release_date = release_date;
    }

    public StringFilter getDescription() {
        return description;
    }

    public void setDescription(StringFilter description) {
        this.description = description;
    }

    public DoubleFilter getDuration() {
        return duration;
    }

    public void setDuration(DoubleFilter duration) {
        this.duration = duration;
    }

    public StringFilter getImdb_id_external_api() {
        return imdb_id_external_api;
    }

    public void setImdb_id_external_api(StringFilter imdb_id_external_api) {
        this.imdb_id_external_api = imdb_id_external_api;
    }

    public StringFilter getImg_url() {
        return img_url;
    }

    public void setImg_url(StringFilter img_url) {
        this.img_url = img_url;
    }

    public StringFilter getAwards() {
        return awards;
    }

    public void setAwards(StringFilter awards) {
        this.awards = awards;
    }

    public LocalDateFilter getDvd_release() {
        return dvd_release;
    }

    public void setDvd_release(LocalDateFilter dvd_release) {
        this.dvd_release = dvd_release;
    }

    public LongFilter getCountryId() {
        return countryId;
    }

    public void setCountryId(LongFilter countryId) {
        this.countryId = countryId;
    }

    public LongFilter getCompanyId() {
        return companyId;
    }

    public void setCompanyId(LongFilter companyId) {
        this.companyId = companyId;
    }

    @Override
    public String toString() {
        return "MovieBCriteria{" +
                (id != null ? "id=" + id + ", " : "") +
                (name != null ? "name=" + name + ", " : "") +
                (release_date != null ? "release_date=" + release_date + ", " : "") +
                (description != null ? "description=" + description + ", " : "") +
                (duration != null ? "duration=" + duration + ", " : "") +
                (imdb_id_external_api != null ? "imdb_id_external_api=" + imdb_id_external_api + ", " : "") +
                (img_url != null ? "img_url=" + img_url + ", " : "") +
                (awards != null ? "awards=" + awards + ", " : "") +
                (dvd_release != null ? "dvd_release=" + dvd_release + ", " : "") +
                (countryId != null ? "countryId=" + countryId + ", " : "") +
                (companyId != null ? "companyId=" + companyId + ", " : "") +
            "}";
    }

}
```
```Java
/**
     * Function to convert MovieBCriteria to a {@link Specifications}
     */
    private Specifications<Movie> createSpecification(MovieBCriteria criteria) {
        Specifications<Movie> specification = Specifications.where(null);
        if (criteria != null) {
            if (criteria.getId() != null) {
                specification = specification.and(buildSpecification(criteria.getId(), Movie_.id));
            }
            if (criteria.getName() != null) {
                specification = specification.and(buildStringSpecification(criteria.getName(), Movie_.name));
            }
            if (criteria.getRelease_date() != null) {
                specification = specification.and(buildRangeSpecification(criteria.getRelease_date(), Movie_.releaseDate));
            }
            if (criteria.getDescription() != null) {
                specification = specification.and(buildStringSpecification(criteria.getDescription(), Movie_.description));
            }
            if (criteria.getDuration() != null) {
                specification = specification.and(buildRangeSpecification(criteria.getDuration(), Movie_.duration));
            }
            if (criteria.getImdb_id_external_api() != null) {
                specification = specification.and(buildStringSpecification(criteria.getImdb_id_external_api(), Movie_.imdbIdExternalApi));
            }
            if (criteria.getImg_url() != null) {
                specification = specification.and(buildStringSpecification(criteria.getImg_url(), Movie_.imgUrl));
            }
            if (criteria.getAwards() != null) {
                specification = specification.and(buildStringSpecification(criteria.getAwards(), Movie_.awards));
            }
            if (criteria.getDvd_release() != null) {
                specification = specification.and(buildRangeSpecification(criteria.getDvd_release(), Movie_.dvd_release));
            }
            if (criteria.getCountryId() != null) {
                specification = specification.and(buildReferringEntitySpecification(criteria.getCountryId(), Movie_.country, Country_.id));
            }
            if (criteria.getCompanyId() != null) {
                specification = specification.and(buildReferringEntitySpecification(criteria.getCompanyId(), Movie_.company, Company_.id));
            }
        }
        return specification;
    }

```

 ——— EXTRA DOCUMENTATION ———

[JHipster official documentation](http://www.jhipster.tech/entities-filtering/)

[Hibernate official documentation](http://docs.jboss.org/hibernate/orm/current/topical/html_single/metamodelgen/MetamodelGenerator.html)

From [Whoger](https://github.com/Whoger) with love to all the Jhipsters around ^^
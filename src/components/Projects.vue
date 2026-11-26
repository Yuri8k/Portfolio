<template>
    <section class="projects section" id="projects">
        <h3 class="section__subtitle">
            Meus <span>trabalhos</span>
        </h3>
        <h2 class="section__title">
            Principais Projetos
        </h2>
        <div class="projects__container container grid">
            <article v-for="project in projects" :key="project.title" class="projects__card">
                <img :src="project.image" :alt="project.title" class="projects__img" loading="lazy">
                <div class="projects__modal">
                    <span class="projects__subtitle">{{ project.category }}</span>
                    <h2 class="projects__title">{{ project.title }}</h2>
                    <p class="projects__description">{{ project.description }}</p>
                    <ul class="projects__tags">
                        <li v-for="tag in project.tags" :key="tag" class="projects__tag">{{ tag }}</li>
                    </ul>
                    <div class="projects__links">
                        <a v-if="project.demo" target="_blank" rel="noopener" :href="project.demo" class="projects__button">
                            Ver projeto <i class="ri-external-link-line"></i>
                        </a>
                        <a v-if="project.code" target="_blank" rel="noopener" :href="project.code" class="projects__button">
                            Código <i class="ri-github-fill"></i>
                        </a>
                    </div>
                </div>
            </article>
        </div>
    </section>
</template>

<script>
import { projects } from '@/data/projects'

export default {
    name: 'Projects',
    data() {
        return { projects }
    }
}
</script>

<style lang="scss">
    .projects {

        &__container {
            row-gap: 2rem;
            justify-content: center;
            padding-block: 1rem;
            @media screen and (min-width: 576px) {
                grid-template-columns: 360px;
                justify-content: center;
            }

            @media screen and (min-width: 768px) {
                grid-template-columns: repeat(auto-fit, 352px);
                align-items: center;
            }

            @media screen and (min-width: 1023px) {
                grid-template-columns: repeat(auto-fit, 350px);
                row-gap: 3rem;
                padding-block: 2.5rem 4rem;
            }

            .projects__card {
                position: relative;
                border-radius: 1rem;
                overflow: hidden;
                height: 100%;

                @media screen and (min-width: 1023px) {
                    &:hover {
                        .projects__modal {
                            bottom: 0;
                        }
                    }
                }

                .projects__img {
                    width: 100%;
                    height: 100%;
                }

                .projects__modal {
                    position: absolute;
                    left: 0;
                    bottom: 0;
                    width: 100%;
                    height: 100%;
                    background: linear-gradient(180deg, hsla(0, 0%, 0%, 0) 0%, hsla(var(--hue), 70%, 40%, .8) 120%);
                    backdrop-filter: blur(4px);
                    --webkit-backdrop-filter: blur(4px);
                    border-radius: 1rem;
                    display: flex;
                    flex-direction: column;
                    align-items: center;
                    justify-content: center;
                    transition: bottom .4s;

                    @media screen and (min-width: 1023px) {
                        bottom: -100%;
                    }

                    .projects__subtitle, .projects__button {
                        color: var(--title-color);
                        font-size: var(--small-font-size);
                    }

                    .projects__subtitle {
                        display: block;
                        margin-bottom: .25rem;
                    }

                    .projects__title {
                        font-size: var(--h2-font-size);
                        margin-bottom: .75rem;
                    }

                    .projects__description {
                        color: var(--title-color);
                        font-size: var(--small-font-size);
                        text-align: center;
                        padding-inline: 1.5rem;
                        margin-bottom: .75rem;
                    }

                    .projects__tags {
                        display: flex;
                        flex-wrap: wrap;
                        justify-content: center;
                        gap: .4rem;
                        padding-inline: 1rem;
                        margin-bottom: 1rem;
                    }

                    .projects__tag {
                        font-size: .75rem;
                        color: var(--title-color);
                        background-color: hsla(0, 0%, 0%, .35);
                        padding: .2rem .6rem;
                        border-radius: 1rem;
                    }

                    .projects__links {
                        display: flex;
                        column-gap: 1.5rem;
                    }

                    .projects__button {
                        display: flex;
                        align-content: center;
                        column-gap: .5rem;
                        font-weight: var(--font-medium);

                        @media screen and (min-width: 1152px) {
                            font-size: var(--normal-font-size);
                        }

                        i {
                            font-size: 1.25rem;
                        }
                    }
                }
            }
        }
    }
</style>
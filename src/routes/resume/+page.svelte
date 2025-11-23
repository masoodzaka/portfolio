<script>
import Experience from "$components/Experience.svelte";
import SectionHeader from "$components/SectionHeader.svelte";
import { ListGroup } from "@sveltestrap/sveltestrap";
</script>

<SectionHeader title="Work Experience" />

<ListGroup flush>
	<Experience start="March 2023" company="Enara Bio" url="https://enarabio.com/">
		<ul class="timeline">
			<li>
				<div class="fw-bold">
					Principal Bioinformatics Scientist <span class="fw-normal text-muted small">(July 2025 &mdash;)</span>
				</div>
				Add details here. 


			</li>
			<li>
				<div class="fw-bold">
					Senior Bioinformatics Scientist <span class="fw-normal text-muted small">(March 2023 - July 2025)</span>
				</div>
				Leading translation of novel dark antigens within the context of longitudinal disease settings to deliver on target characterisation projects. Develop, deploy and implement bioinformatics pipelines for public and proprietary high dimensional datasets to support the cutting-edge Enara Bio Dark Antigen Platform (EDAPT) platform and delivery of target discovery campaigns. 
				Collaborate with project lead and team directors across all functions to design and execute data analysis solutions, aiming to identify biomarkers beyond known proteome.
				Plan independently, organise, prioritise and execute day to day tasks to ensure the smooth progress of computational biology initiatives. 
				Mentor junior computational biology team members, fostering a collaborative and innovative work environment.			
			</li>
		</ul>
	</Experience>

	<Experience start="August 2021" end="February 2023" company="National Horizon Centre" url="https://www.tees.ac.uk/minisites/nhc/">
		<ul class="timeline">
			<li>
				<div class="fw-bold">Scientific Experimental Officer  <span class="fw-normal text-muted small"> (August 2021 - March 2023)</span>

				</div>
				Add details here.
			</li>
			<li>
				<div class="fw-bold">Reseach Associate - Cancer  <span class="fw-normal text-muted small">(November 2019 - August 2021)</span>
			
				</div>
				Add details here.
			</li>
		</ul>
	</Experience>
	<Experience start="August 2017" end="November 2019" company="Wolfson Childhood Cancer Centre" url="https://www.ncl.ac.uk/cancer/about-us/our-locations-and-facilities/herschel-building/">
		<ul class="timeline">
			<li>
				<div class="fw-bold">Reseach Associate - Cancer </div>
				Add details here.
			</li>
		</ul>
	</Experience>
</ListGroup>

<SectionHeader title="Education" />

<ListGroup flush>
	<Experience start="January 2012" end="July 2017" company="School of Computing and Engineering" url="https://www.bradford.ac.uk/faculties/management-sciences-engineering/computing-engineering/">
		<div class="fw-bold">PhD in Genomics and Bioinformatics, </div>
		Studied the effect of XYZ...
	</Experience>
	<Experience start="September 2008" end="May 2010" company="School of Molecular and Cellular Biology" url="https://biologicalsciences.leeds.ac.uk/molecular-and-cellular-biology">
		<div class="fw-bold">Master of Research in Bioinformatics and Computational Biology</div>
	</Experience>
		<Experience start="September 2006" end="July 2008" company="School of Life Sciences" url="https://www.bradford.ac.uk/external/">
		<div class="fw-bold">BSc (Hons) in Biological Sciences and Informatics</div>
	</Experience>
</ListGroup>

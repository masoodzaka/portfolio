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
				Team lead for companywide antigen discovery to meet the corporate goals of 2025-2026.
				Develop, deploy and implement bioinformatics pipelines for public and proprietary high dimensional datasets to support the cutting-edge Enara Bio Dark Antigen Platform (EDAPT).
				Collaborate with project lead and team directors to design and execute data analysis solutions, aiming to identify biomarkers beyond known proteome.
				Mentor junior computational biology team members, fostering a collaborative and innovative work environment.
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
				Providing leadership to institute research projects on genomics, transcriptomics and proteomics data, utilising state-of-the-art bioinformatics approaches.
				Designed and executed robust data analysis pipelines for processing intricate biodata for delivery of novel target drug targets with particular focus on oncology projects.
				Collaborated with stakeholders including doctoral research students, academics and industry partners for bioinformatics project delivery.
				Designed curriculum, materials, and computer resourcing for CPD training courses on genomics, bioinformatics and data science.
	
			</li>
			<li>
				<div class="fw-bold">Research Associate in Cancer Genomics and Bioinformatics  <span class="fw-normal text-muted small">(November 2019 - August 2021)</span>
				</div>
				Led the development of NGS end-to-end solution for mutational profiling of whole genome and exome data.
				Integrated, modelled, and stratified clinical data to enhance understanding of genomic markers.
				Disseminated research findings through publications, presentations, and engagements with the scientific community.
				Contributed to grant writing and funding proposals.
			</li>
		</ul>
	</Experience>
	<Experience start="August 2017" end="November 2019" company="Wolfson Childhood Cancer Centre" url="https://www.ncl.ac.uk/cancer/about-us/our-locations-and-facilities/herschel-building/">
		<ul class="timeline">
			<li>
				<div class="fw-bold">Research Associate in Cancer Genomics and Bioinformatics <span class="fw-normal text-muted small">(August 2017 - November 2019)</span></div>
				Developed and implemented NGS analysis pipelines for variant discovery in whole exome and RNA-Seq data at bulk and single-cell levels.
				Designed data analysis workflows for high-resolution arrays contributing to comprehensive understanding of cancer genomics.
				Created pipelines for visualisation of genomic variants, facilitating interpretation of complex data.
				Supervised and trained junior staff members, undergraduates, and master's students.
			</li>
		</ul>
	</Experience>
</ListGroup>

<SectionHeader title="Education" />

<ListGroup flush>
	<Experience start="January 2012" end="July 2017" company="University of Bradford" url="https://www.bradford.ac.uk/faculties/management-sciences-engineering/computing-engineering/">
		<div class="fw-bold">PhD in Genomics, Bioinformatics and Data Science</div>
		Research project entitled "Bioinformatics and system genomic approaches for the discovery of robust gene signatures in triple negative breast cancer" with Professor Yonghong Peng and Dr Savas Konur.
	</Experience>
	<Experience start="September 2008" end="May 2010" company="University of Leeds" url="https://biologicalsciences.leeds.ac.uk/molecular-and-cellular-biology">
		<div class="fw-bold">Master of Research in Bioinformatics and Computational Biology</div>
		Research project entitled "applications of bioinformatics approaches to identify novel protein recognition/signaling molecules in peptidases" with Professor Elwyn Isaac.
	</Experience>
	<Experience start="September 2004" end="July 2008" company="University of Bradford" url="https://www.bradford.ac.uk/external/">
		<div class="fw-bold">BSc (Hons) in Biological Sciences and Informatics</div>
	</Experience>
</ListGroup>


<SectionHeader title="Publications" />

<div class="fw-bold mb-3">2022</div>
<ul>
	<li><strong>Danilenko M, Zaka M, et al.</strong> Single-cell DNA sequencing identifies risk-associated clonal complexity and evolutionary trajectories in childhood medulloblastoma development. <em>Acta Neuropathology</em>. PMID: 35831448</li>
	<li><strong>Bomken S, Zaka M, et al.</strong> Molecular characterisation and clinical outcome of B-cell precursor acute lymphoblastic leukaemia with IG-MYC rearrangement. <em>Haematologica</em>. PMID: 35484682</li>
</ul>

<div class="fw-bold mb-3 mt-3">2021</div>
<ul>
	<li><strong>Newman AM, Zaka M, et al.</strong> Genomic abnormalities of TP53 define distinct risk groups of paediatric B-cell non-Hodgkin lymphoma. <em>Leukemia</em>. PMID: 34675373</li>
</ul>

<div class="fw-bold mb-3 mt-3">2020</div>
<ul>
	<li><strong>Zaka M, et al.</strong> Model-Based Integration Analysis Revealed Presence of Novel Prognostic miRNA Targets and Important Cancer Driver Genes in Triple-Negative Breast Cancers. <em>Cancers</em>. PMID: 32182819</li>
</ul>

<div class="fw-bold mb-3 mt-3">2019</div>
<ul>
	<li><strong>Zhou P, Blain AE, Newman AM, Zaka M, et al.</strong> Sporadic and endemic Burkitt lymphoma have frequent FOXO1 mutations but distinct hotspots in the AKT recognition motif. <em>Blood Advance</em>. PMID: 31300419</li>
</ul>
<SectionHeader title="Abstracts" />

<div class="fw-bold mb-3">2018</div>
<ul>
	<li><strong>Newman AM, Zaka M, et al.</strong> Biallelic inactivation of TP53 is associated with an increased risk of relapse in paediatric B-cell non-Hodgkin lymphoma (B-NHL). <em>Br J Haematol</em>.</li>
	<li><strong>Newman AM, Zhou P, Zaka M, et al.</strong> Genomic landscape of adult and paediatric B-cell Non-Hodgkin lymphoma. <em>Br J Haematol</em>. PMID: 30230525</li>
	<li><strong>Zaka M, et al.</strong> Integrated analysis of the genomic and microRNA landscapes identifies dysregulated pathways associated with relapsed paediatric B-cell Non-Hodgkin lymphoma. <em>Br J Haematol</em>. PMID: 30230525</li>
</ul>

<div class="fw-bold mb-3 mt-3">2015</div>
<ul>
	<li><strong>A Hassan, Zaka M, et al.</strong> Integrated Analysis of Gene Expression Data for Colon Cancer Biomarker Discovery. <em>IEEE Symposium Series on Computational Intelligence</em>.</li>
</ul>

<div class="fw-bold mb-3 mt-3">2014</div>
<ul>
	<li><strong>Zaka M, et al.</strong> Microarray big data integrated analysis to identify robust diagnostic signatures for triple negative breast cancer. <em>2014 IEEE Symposium on Computational Intelligence in Big Data (CIBD)</em>.</li>
	<li><strong>Zaka M, et al.</strong> Integrated microarray analytics for the discovery of gene signatures for triple-negative breast cancer. <em>14th UK Workshop on Computational Intelligence</em>.</li>
</ul>